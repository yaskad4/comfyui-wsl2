# Guía de instalación: ComfyUI en WSL2 (con NVIDIA)

Guía de referencia basada en una instalación real sobre **Windows 11 + WSL2 + Ubuntu 22.04 + RTX 3090**. Incluye todos los comandos, configuraciones y los percances reales encontrados durante el proceso, con su solución.

> **Nota honesta sobre el rendimiento:** en pruebas reales, los **tiempos de generación en WSL2 y en Windows fueron prácticamente iguales** (en este hardware, con estos modelos). **No** esperes un salto de velocidad. Las ventajas reales de WSL2 son otras: ecosistema de IA nativo, herramientas de optimización que se instalan sin pelear, control fino de RAM/swap, ambientes aislados y la posibilidad de compartir ComfyUI por red (ver guía de Tailscale).

---

## Índice

1. [Requisitos previos](#1-requisitos-previos)
2. [Verificar WSL y la GPU](#2-verificar-wsl-y-la-gpu)
3. [Mover WSL a un disco rápido (SSD/NVMe)](#3-mover-wsl-a-un-disco-rápido-ssdnvme)
4. [Instalar ComfyUI](#4-instalar-comfyui)
5. [Instalar ComfyUI-Manager](#5-instalar-comfyui-manager)
6. [Instalar Triton](#6-instalar-triton)
7. [Actualizar CUDA Toolkit (⚠️ CUDA 11.5 no sirve)](#7-actualizar-cuda-toolkit)
8. [Instalar SageAttention](#8-instalar-sageattention)
9. [Verificar que SageAttention esté activo](#9-verificar-que-sageattention-esté-activo)
10. [Permitir Custom Nodes externos](#10-permitir-custom-nodes-externos)
11. [Resolver el error "Killed" (RAM/Swap)](#11-resolver-el-error-killed-ramswap)
12. [Chequeo final](#12-chequeo-final)
13. [Resumen de percances](#13-resumen-de-percances)

---

## 1. Requisitos previos

- Windows 11 (o Windows 10 actualizado).
- GPU NVIDIA compatible con CUDA (aquí: RTX 3090).
- **Drivers NVIDIA instalados en Windows** (NO dentro de Linux — WSL los toma del host).

Verificar que WSL esté instalado y en versión 2:

```powershell
wsl --version
```

Salida esperada (similar):

```text
WSL version: 2.7.7.0
Kernel version: 6.18.x
```

Si no está instalado:

```powershell
wsl --install --web-download
```
Y si necesitas actualizar:

```powershell
wsl --update --web-download
```

Reiniciá cuando lo pida.

---

## 2. Verificar WSL y la GPU

Abrí Ubuntu y comprobá que la GPU se ve desde Linux:

```bash
nvidia-smi
```

Salida esperada (similar):

```text
NVIDIA GeForce RTX 3090
CUDA Version: 13.1
```

> ✅ Si aparece tu placa, WSL ya usa **GPU-PV** (paravirtualización) automáticamente. **No** hace falta ningún passthrough manual.
> ❌ Si NO aparece, actualizá los drivers NVIDIA **en Windows** y volvé a probar.

---

## 3. Mover WSL a un disco rápido (SSD/NVMe)

Recomendado para IA: los modelos son archivos grandes y conviene tenerlos en tu disco más veloz.

> ⚠️ **ADVERTENCIA:** este proceso **borra y reimporta** la distribución. Hacelo **antes** de instalar ComfyUI, o hacé un backup. El comando `unregister` elimina la distro (pero ya tendrás el `.tar` exportado).

Apagar WSL:

```powershell
wsl --shutdown
```

Exportar la distribución a un `.tar` (ejemplo: disco E, NVMe):

```powershell
wsl --export Ubuntu-22.04 E:\WSL\ubuntu2204.tar
```

Eliminar la distribución vieja (ya tenés el `.tar`):

```powershell
wsl --unregister Ubuntu-22.04
```

Importar en la nueva ubicación:

```powershell
wsl --import Ubuntu-22.04 E:\WSL\Ubuntu-22.04 E:\WSL\ubuntu2204.tar --version 2
```

Verificar que el disco virtual quedó en su lugar:

```powershell
Get-ChildItem E:\WSL\Ubuntu-22.04 -Filter *.vhdx
```

Debe aparecer un archivo `ext4.vhdx`.

---

## 4. Instalar ComfyUI

Crear carpeta de trabajo:

```bash
mkdir -p ~/AI
cd ~/AI
```

Clonar el repositorio oficial:

```bash
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
```

Crear y activar un entorno virtual:

```bash
python3 -m venv venv
source venv/bin/activate
```

> Cuando el entorno está activo, verás `(venv)` al inicio de la línea de la terminal.

Actualizar pip e instalar PyTorch con CUDA:

```bash
pip install --upgrade pip
pip install torch torchvision torchaudio
```

Instalar dependencias de ComfyUI:

```bash
pip install -r requirements.txt
```

Utilidades recomendadas + ffmpeg:

```bash
pip install accelerate safetensors sentencepiece
sudo apt install -y ffmpeg
```

---

## 5. Instalar ComfyUI-Manager

```bash
cd ~/AI/ComfyUI/custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager.git
```

**Primer arranque de prueba:**

```bash
cd ~/AI/ComfyUI
source venv/bin/activate
python main.py
```

Abrí en el navegador de Windows:

```text
http://localhost:8188
```

Si carga ComfyUI, la base está funcionando. Ahora vienen las herramientas de optimización.

---

## 6. Instalar Triton

Chequear si ya está:

```bash
python -c "import triton; print(triton.__version__)"
```

Si no está:

```bash
pip install triton
```

---

## 7. Actualizar CUDA Toolkit

> 🔥 **PERCANCE #1 — CUDA 11.5 no sirve.** Ubuntu 22.04 trae CUDA 11.5 por defecto, que **no** compila SageAttention.

Verificar la versión actual:

```bash
nvcc --version
```

Si aparece `release 11.5`, seguí estos pasos.

Eliminar el toolkit viejo:

```bash
sudo apt remove -y nvidia-cuda-toolkit
```

Instalar el repositorio oficial de NVIDIA **para WSL** (`wsl-ubuntu`) e instalar CUDA 13:

```bash
cd /tmp
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y cuda-toolkit-13-0
```

Configurar variables de entorno (sesión actual):

```bash
export CUDA_HOME=/usr/local/cuda-13.0
export PATH=$CUDA_HOME/bin:$PATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
```

Verificar (debe decir CUDA 13):

```bash
nvcc --version
```

Hacer las variables permanentes (se aplican en cada arranque de Ubuntu):

```bash
echo 'export CUDA_HOME=/usr/local/cuda-13.0' >> ~/.bashrc
echo 'export PATH=$CUDA_HOME/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
```

---

## 8. Instalar SageAttention

> 🔥 **PERCANCE #2 — Compilación.** Con `setuptools` ≥ 82 la compilación falla. Hay que fijar una versión anterior y usar `--no-build-isolation`.

Instalar dependencias de build (ojo con la versión de setuptools):

```bash
pip install wheel ninja
pip install "setuptools<82"
```

Clonar y compilar (activando el venv de ComfyUI):

```bash
cd ~/AI
git clone https://github.com/thu-ml/SageAttention.git
cd ~/AI/SageAttention
source ~/AI/ComfyUI/venv/bin/activate
pip install . --no-build-isolation
```

> `--no-build-isolation` hace que use las librerías del entorno actual. Sin esto, también falla.

---

## 9. Verificar que SageAttention esté activo

> Error silencioso frecuente: creer que SageAttention está activo cuando no lo está.

Arrancar con el flag específico:

```bash
python main.py --use-sage-attention
```

Buscar en el log:

```text
Using sage attention
```

- ✅ `Using sage attention` → activo.
- ❌ `Using pytorch attention` → **NO** está activo (aunque ComfyUI funcione igual). Revisá los pasos 7 y 8.

---

## 10. Permitir Custom Nodes externos

Para habilitar la instalación de ciertos nodos externos desde el Manager:

```bash
nano ~/AI/ComfyUI/user/__manager/config.ini
```

Cambiar el nivel de seguridad:

```ini
security_level = weak
```

> ⚠️ `weak` baja la guardia de seguridad. Usalo solo si sabés qué instalás y de dónde. Reiniciá ComfyUI tras el cambio.

---

## 11. Resolver el error "Killed" (RAM/Swap)

> 🔥 **PERCANCE #3 — "Killed" ≠ falta de VRAM.** Si la generación muere con un seco `Killed`, casi nunca es la VRAM: es la **RAM del sistema** que WSL2 tiene limitada.

Diagnóstico (confirmar la causa):

```bash
dmesg -T | tail -50
```

Si ves algo como:

```text
Out of memory: Killed process python
```

…es RAM del sistema, no VRAM.

### Solución: ampliar RAM y Swap de WSL2

> 🔥 **PERCANCE #4 — El archivo `.wslconfig.txt` fantasma.** Windows oculta las extensiones conocidas, así que el Bloc de notas puede guardar `.wslconfig.txt` sin que lo veas, y WSL lo ignora.

Crear el archivo en la carpeta de tu usuario de Windows:

```text
C:\Users\TU_USUARIO\.wslconfig
```

Contenido (ajustá los 3 primeros valores segun tu PC):

```ini
[wsl2]
memory=40GB
processors=12
swap=32GB
networkingMode=mirrored
dnsTunneling=true
autoProxy=true

[experimental]
hostAddressLoopbak=true
```

> ⚠️ El archivo debe llamarse EXACTAMENTE `.wslconfig` — **NO** `.wslconfig.txt`.
> Activá "mostrar extensiones de archivo" en el Explorador de Windows, o creá el archivo desde la terminal, para asegurarte del nombre.

> 💡 **Continuidad (guía de Tailscale):** este mismo archivo se amplía después con claves de red (`networkingMode=mirrored` y un bloque `[experimental]`). Si vas a compartir ComfyUI por red, tenelo presente.

Aplicar los cambios:

```powershell
wsl --shutdown
```

Verificar dentro de Ubuntu:

```bash
free -h
```

Debe mostrar ~40 GiB de RAM y ~32 GiB de Swap (o los valores que hayas puesto).

---

## 12. Chequeo final

Arrancar ComfyUI optimizado:

```bash
python main.py --use-sage-attention
```

Buscar en el log estas cuatro señales:

```text
Device: cuda:0 NVIDIA GeForce RTX 3090
Using sage attention
Total VRAM 24575 MB
Starting server
```

Abrir en el navegador:

```text
http://localhost:8188
```

### Resultado final

- ✅ WSL2 sobre SSD/NVMe rápido
- ✅ CUDA 13
- ✅ PyTorch con CUDA
- ✅ Triton
- ✅ SageAttention compilado y activo
- ✅ ComfyUI-Manager
- ✅ Control de RAM/Swap configurado
- ✅ Acceso desde el navegador de Windows
- ✅ Listo para Flux, SDXL, LTX Video, Wan 2.2, Hunyuan y otros modelos modernos

---

## 13. Resumen de percances

| # | Síntoma | Causa real | Solución |
|---|---------|-----------|----------|
| 1 | SageAttention no compila | CUDA 11.5 por defecto en Ubuntu 22.04 | Instalar CUDA 13 desde el repo `wsl-ubuntu` (paso 7) |
| 2 | La compilación de SageAttention explota | `setuptools` ≥ 82 | `pip install "setuptools<82"` + `--no-build-isolation` (paso 8) |
| 3 | La generación muere con `Killed` | RAM del sistema (no VRAM) agotada | Ampliar `memory` y `swap` en `.wslconfig` (paso 11) |
| 4 | El `.wslconfig` "no hace nada" | Windows guardó `.wslconfig.txt` oculto | Verificar el nombre exacto sin `.txt` (paso 11) |
| — | ComfyUI corre sin acelerar | SageAttention no se activó (error silencioso) | Verificar `Using sage attention` en el log (paso 9) |

---

## Enlaces oficiales

> ⚠️ Verificá siempre las URLs oficiales antes de publicar.

- ComfyUI: `https://github.com/comfyanonymous/ComfyUI`
- ComfyUI-Manager: `https://github.com/ltdrdata/ComfyUI-Manager`
- SageAttention: `https://github.com/thu-ml/SageAttention`
- CUDA Toolkit (WSL): repositorio oficial de NVIDIA (`wsl-ubuntu`)
