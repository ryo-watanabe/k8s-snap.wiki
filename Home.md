## Notes on 2021/04
- セキュリティ的に snaposhot カスタムリソースに kubeconfig を残さないオプション（tgz 内も同様）が必要
## Notes on 2021/03
- deprecated になるリソースの扱いを考えた方が良い？　snapshot の仕様上 CRD は複数バージョンあっても一つのバージョンしか解凍されなかったりする・・・。
## Notes on 2021/01
- CSI で共有 NAS PV 作成時に 0755 で作るとroot権限じゃないコンテナから使えないことがある（grafanaなど）⇒　0777 にすれば良い？or オプションに出す？ NAS の / はどんな権限になってる？
- v1.20 のクラスタから k8s-snap を採ると /api/ /apis/ のコンテンツパスがすべて空文字になっている（採れていない？）。コンテント数はそれなりの数字になっている。
⇒　Unstructured.GetSelfLink() の出力が空文字列になること（多分バグ？）が原因のもよう。
https://godoc.org/k8s.io/apimachinery/pkg/apis/meta/v1/unstructured#Unstructured.GetSelfLink
これをスナップショット tgz 内でファイルパスに使っているので、データの実体は採れるが解凍するとき不都合がおきる。
v1.19 ではこの症状はない。
- v1.20 の kubelet は PV のマウント時にノードのマウントポイントの作成を CSI に任せてくる⇒ 修正して動作確認済み ⇒ ryo-watanabe/nfcl-nas-csi-driver にはマージ済み
https://github.com/ryo-watanabe/nfcl-nas-csi-driver/commit/93d6305d35986e4e070e12121fb26966d9ae8076

