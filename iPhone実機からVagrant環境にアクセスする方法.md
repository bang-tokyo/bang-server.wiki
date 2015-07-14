1. MacのネットワークIPアドレスを調べる

 システム環境設定 > ネットワーク　> 使っているWifiの詳細表示 > TCP/IP > IPv4アドレス

2. Vagrantfileを以下のnetworkに関する設定は以下のように設定
 ```
 config.vm.network :public_network, ip: "10.0.1.23", :bridge => "en0: Wi-Fi (AirPort)"
 ```
 注:10.0.1.23は1で調べたIPアドレスの下桁を適当に修正
 この時は1で調べたIPアドレスは10.0.1.18だった。
 下記の設定だけでVagrantを再起動、起動後にVagrant環境に入って
 ifconfigコマンドで起動したら10.0.1.23で自動割り当てされてたのでそれを使うことにした。
 ```
 config.vm.network :public_network
 ```

3. Vagrantリロードして設定したIPアドレスでアクセスできることを確認
 ```
 $ vagrant reload
 $ ping 10.0.1.23
 ```

4. Macにdnsmasqをインストール
 ```
 $ brew install dnsmasq
 ```

5. dnsmasqの設定ファイル群の作成
 ```
 $ cp $(brew list dnsmasq | grep /dnsmasq.conf.example$) /usr/local/etc/dnsmasq.conf
 $ sudo cp $(brew list dnsmasq | grep /homebrew.mxcl.dnsmasq.plist$) /Library/LaunchDaemons/
 $ sudo launchctl load /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
 ```

6. dnsmasq.confの設定変更
 ```
 $ sudo vim /usr/local/etc/dnsmasq.conf
 以下の一行を追加
 address=/api.bang.com/10.0.1.23
 ```

7. dns resolverの設定
 ```
 $ sudo vim /etc/resolver/api.bang.com
 以下の一行を追加
 nameserver 127.0.0.1
 ```

8. Dnsmasqを起動
 ```
 $ dscacheutil -flushcache
 $ sudo launchctl start homebrew.mxcl.dnsmasq
 ```

8. 疎通確認
 ```
 ping -c 1 api.bang.com
 ```

9. iPhoneのDNSをDnsmasqを参照するように設定変更

 設定 > Wifi > 現在使ってるWifiの詳細表示 > DNSの部分を自分のMacのIPに変更

 下記のURLをiPhoneのsafariなどでアクセスしてJSONがかえってきたら成功
 ```
 http://api.bang.com:3000/v1/users/1
 ```


## 上手く行かなくなった時
細動してみる
```
sudo launchctl unload /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
sudo launchctl load /Library/LaunchDaemons/homebrew.mxcl.dnsmasq.plist
```
