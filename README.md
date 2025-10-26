Arquivos necessários para criar uma imagem bootável de sistema Linux para a placa **Orange Pi 3 LTS**.

## 📁 Arquivos incluídos

### 1. `u-boot-sunxi-with-spl-orangepi3-lts.bin`
Binário compilado do U-Boot (bootloader) específico para Orange Pi 3 LTS.

**Função:** Inicializa o hardware e carrega o kernel Linux.

**Como aplicar:**
```bash
sudo dd if=u-boot-sunxi-with-spl-orangepi3-lts.bin of=/dev/sdX bs=1024 seek=8 conv=notrunc
```
⚠️ **Atenção:** Substitua `/dev/sdX` pelo dispositivo do cartão SD (ex: `/dev/sdb`), **não** use a partição (ex: ~~`/dev/sdb1`~~).

---

### 2. `sun50i-h6-orangepi-3-lts.dtb`
Device Tree Blob - especifica as informações de hardware da placa.

**Função:** Informa ao kernel Linux quais dispositivos estão disponíveis (CPU, memória, GPIO, USB, HDMI, Ethernet, etc).

**Localização:** Copiar para `/boot/dtbs/allwinner/sun50i-h6-orangepi-3-lts.dtb`

---

### 3. `extlinux.conf`
Arquivo de configuração que indica ao U-Boot como inicializar o sistema.

**Localização:** `/boot/extlinux/extlinux.conf`

**Conteúdo:**
```
label Arch Linux ARM
    kernel /Image
    initrd /initramfs-linux.img
    fdt /dtbs/allwinner/sun50i-h6-orangepi-3-lts.dtb
    append root=PARTUUID=XXXXXXXX-02 rw rootwait console=tty0 console=ttyS0,115200 audit=0
```

**O que cada linha faz:**
- `kernel /Image` → Caminho do kernel Linux
- `initrd /initramfs-linux.img` → Sistema de arquivos inicial (carrega módulos e monta o rootfs)
- `fdt /dtbs/...` → Device Tree Blob (mapa do hardware)
- `append root=PARTUUID=...` → Parâmetros do kernel:
  - `root=PARTUUID=...` → Partição raiz do sistema
  - `rw` → Montar com leitura e escrita
  - `rootwait` → Esperar o dispositivo estar pronto
  - `console=tty0` → Saída no HDMI/monitor
  - `console=ttyS0,115200` → Saída na porta serial (debug)
  - `audit=0` → Desabilita auditoria (melhora performance)

⚠️ **Importante:** Substitua `XXXXXXXX-02` pelo PARTUUID real da sua partição root. Descubra com:
```bash
sudo blkid /dev/sdX2 | grep -o 'PARTUUID="[^"]*"'
```

---

## 🚀 Guia rápido de instalação

### 1. Particionar o cartão SD
```bash
export CARD=/dev/sdX  # Substitua X pela letra correta

# Criar tabela de partição
sudo fdisk $CARD
# Digite: o → n → p → 1 → 2048 → +200M → t → c → n → p → 2 → Enter → Enter → w

# Formatar partições
sudo mkfs.vfat ${CARD}1      # Partição boot
sudo mkfs.ext4 ${CARD}2      # Partição root
```

### 2. Instalar o U-Boot
```bash
sudo dd if=u-boot-sunxi-with-spl-orangepi3-lts.bin of=$CARD bs=1024 seek=8 conv=notrunc
```

### 3. Instalar sistema operacional
```bash
# Montar partições
sudo mount ${CARD}1 /mnt/boot
sudo mount ${CARD}2 /mnt/root

# Extrair sistema (exemplo com Arch Linux ARM)
sudo tar -xpvf ArchLinuxARM-aarch64-latest.tar.gz -C /mnt/root

# Mover arquivos de boot
sudo mv /mnt/root/boot/* /mnt/boot/

# Copiar Device Tree Blob
sudo cp sun50i-h6-orangepi-3-lts.dtb /mnt/boot/dtbs/allwinner/

# Criar configuração de boot
sudo mkdir -p /mnt/boot/extlinux
sudo cp extlinux.conf /mnt/boot/extlinux/

# Sincronizar e desmontar
sudo sync
sudo umount /mnt/boot /mnt/root
```
🔗 Referências

- [Orange Pi Build System](https://github.com/orangepi-xunlong/orangepi-build)
- [Arch Linux ARM](https://archlinuxarm.org/)
- [U-Boot Documentation](https://u-boot.readthedocs.io/)

