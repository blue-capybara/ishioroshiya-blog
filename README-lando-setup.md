# Lando + Docker Desktop 再起動ガイド

## 現在の環境

- macOS: Ventura / Sonoma
- Docker Desktop: v4.49.0 (vmnetd 対応)
- Lando: v3.21+
- Site: wp-test.lndo.site
- PHP: 8.1 / MariaDB 10.6 / Apache

## Docker VMNETD 修復メモ

万一 Lando 起動時にエラーが出た場合：

```bash
# vmnetd修復（Docker権限デーモン）
sudo "/Applications/Docker.app/Contents/MacOS/install" vmnetd
sudo launchctl bootstrap system /Library/LaunchDaemons/com.docker.vmnetd.plist
sudo launchctl kickstart -k system/com.docker.vmnetd
```
