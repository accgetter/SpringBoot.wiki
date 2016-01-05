https://boxfuse.com/getstarted/springboot

ここの手順通りやってみた。
確かに簡単にec2にて動くようになったが、いくつか問題が。

1. 既存のEC2インスタンスにデプロイするのではなく、EC2のローンチもboxfuseがやる
2. 1の際、リージョン、VPC、Subnetなどが選択できない
3. 初回だけかもしれないが結構時間がかかる。（AMIを作成したりしてる）