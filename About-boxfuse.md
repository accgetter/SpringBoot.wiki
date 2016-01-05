https://boxfuse.com/getstarted/springboot

ここの手順を実行<br>
ec2にて動くようになったがいくつか問題あり。<br>

1. 既存のEC2インスタンスにデプロイするのではなく、EC2のローンチもboxfuseがやる
2. 1の際、リージョン、VPC、Subnetなどが選択できない
3. 初回だけかもしれないが結構時間がかかる。（buildしてimageファイルを作成している模様。またAwsAMIを作成したりしてる）

virtual boxのimageファイルを作成するようなので動作するアプリをimageファイルで起動してすぐに動きを見ることはできそう。