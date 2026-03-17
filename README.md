# Fedora 42 Base para Calamares

## O que é este arquivo?

Arquivo compactado (tar.xz) contendo a base mínima do Fedora 42 (~30MB) para ser usada pelo Calamares na instalação do sistema no PC do usuário.

## Como usar no Calamares

### 1. No seu LiveCD/LiveUSB
O Calamares deve ser configurado para:

1. **Baixar** o arquivo do GitHub:
   ```
   https://github.com/lucasgertke11-bot/fedora-42-base/releases/latest/download/fedora-42-base.tar.xz
   ```

2. **Descompactar** no diretório de instalação (ex: `/mnt`):
   ```bash
   tar -xf fedora-42-base.tar.xz -C /mnt
   ```

3. **Configurar** o sistema:
   - Criar usuário e senha
   - Configurar rede
   - Instalar bootloader (GRUB)
   - Gerar fstab

### 2. Estrutura dos arquivos

Após descompactar, o Calamares encontrará:
- `/bin`, `/sbin`, `/usr` - binários e bibliotecas
- `/etc` - configurações do sistema
- `/var` - arquivos variáveis
- `/lib`, `/lib64` - bibliotecas compartilhadas

### 3. Pós-instalação

Após a instalação base, você pode instalar:
- Interface gráfica (KDE Plasma, GNOME, XFCE, etc)
- Drivers
- Aplicativos adicionais

Basta usar `dnf install` normalmente após a instalação.

## Tamanho

- Compactado: ~30MB
- Descompactado: ~124MB

## Requisitos do sistema

- Kernel Linux (fornecido pelo seu LiveCD)
- Bootloader (GRUB)
- Arquitectura: x86_64

## Download direto

```
https://github.com/lucasgertke11-bot/fedora-42-base/releases/latest/download/fedora-42-base.tar.xz
```