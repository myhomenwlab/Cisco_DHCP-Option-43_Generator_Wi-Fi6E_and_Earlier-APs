# Cisco DHCP Option 43 Generator (Wi-Fi 6E and Earlier APs)

Ciscoの無線AP向けのDHCP Option 43のHEX値を生成します。

👉 GitHub Pages: https://myhomenwlab.github.io/Cisco_DHCP-Option-43_Generator_Wi-Fi6E_and_Earlier-APs/

## 説明
* Ciscoの無線APがWireless LAN Controllerを検出するためのDHCP Option 43を生成するツールです。
* 入力されたWLCのIPv4アドレスを元に16進数 (HEX)形式で出力します。
* 本ツールはクライアント側のJavaScriptによって動作しており、外部のサーバーには送信を行いません。
* Wi-Fi 7 AP (CW917x)ではDHCP Option 43の書式が異なり、本ツールでは対応していません。

## 関連ツール
* Wi‑Fi 7 向け（FOM）リポジトリ（参考）:
  * GitHub repo: [Cisco DHCP Option 43 Generator (Wi‑Fi 7 APs - FOM)](https://github.com/myhomenwlab/Cisco_DHCP-Option-43_Generator_Wi-Fi7-FOM)
  * GitHub Pages: https://myhomenwlab.github.io/Cisco_DHCP-Option-43_Generator_Wi-Fi7-FOM/

Wi‑Fi 7 向けのリポジトリ側でも Wi‑Fi 6E 向けツールを「関連ツール」として参照しています。相互にリンクを設けることで、利用者が対象デバイスに応じたツールへたどり着きやすくなります。
