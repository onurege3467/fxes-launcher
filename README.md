# Fxes Launcher

Fxes Minecraft sunucusu için fork tabanlı launcher dağıtım dosyaları.

- `distro/distribution.json` — launcher'ın indirme kataloğu
- `distro/files/` — Fabric loader + modlar (vanilla dosyalarını launcher Mojang'dan indirir)

## Launcher

Launcher kodunun kendisi `forks/helios-launcher/` altında ayrı bir repo'da yaşar.
Bu repo sadece dağıtım (indirme) dosyalarını barındırır.

Launcher bu repo'yu şu URL'den okur:
`https://raw.githubusercontent.com/onurege3467/fxes-launcher/main/distro/distribution.json`
