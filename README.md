# iplass_study1

## 概要
* iPlass をとりあえず動かしてみる

iPlass  
https://iplass.org/  
> iPLAssとは、エンタープライズクラスのシステム開発における生産性向上を主目的とした、javaベースの開発プラットフォームです。  
> MVCパターンベースの開発フレームワーク上にノンプログラミングでの開発を可能とする機能を提供し、高い生産性とカスタマイズ性を両立させます。

## 詳細

### 起動とログイン

iPlass - はじめる - Dockerで起動  
https://iplass.org/intro/  

DockerHub - iplass/iplass-standalone  
https://hub.docker.com/r/iplass/iplass-standalone/  
※Overview に日本語の詳細な説明あり  

```sh
docker compose up -d
```

http://localhost:8080/iplass  
ID: admin  
PW: iplass  

![alt text](docs/images/1759435014404.png)  
![alt text](docs/images/1759435118309.png)  

### チュートリアル - ベーシック

詳細な手順は以下を参照  
https://iplass.org/docs/gettingstarted/basic/index.html  

#### AdminConsoleの起動

右上のユーザー名 > 管理・設定  
![alt text](docs/images/1759435614652.png)  
![alt text](docs/images/1759435698624.png)  

#### Entityの作成

商品カテゴリと商品エンティティを作成する。

Name: `tutorial.product.ProductCategory`  
DisplayName: `商品カテゴリ`  

Name: `tutorial.product.Product`  
DisplayName: `商品`  

MetaDataSettings > Data Model > Entity > エンティティを作成する  
![alt text](docs/images/1759435816708.png)  
![alt text](docs/images/1759435886324.png)  
![alt text](docs/images/1759435919736.png)  

#### Entityの参照

商品カテゴリに親カテゴリへの参照を設定する。

ProductCategory をダブルクリック  
![alt text](docs/images/1759436797277.png)  

Properties > Add  
![alt text](docs/images/1759436850017.png)  

Name: `parentCategory`  
DisplayName: `親カテゴリ`  
Type: `Reference`  
参照エンティティ: `tutorial.product.ProductCategory`  
OK  
![alt text](docs/images/1759437068975.png)  

Save ※忘れずに！  
![alt text](docs/images/1759437506269.png)  
![alt text](docs/images/1759437526383.png)  
![alt text](docs/images/1759437540358.png)  

#### 商品Entityの定義

商品エンティティに価格と商品カテゴリへの参照を設定する。

Product をダブルクリック  
![alt text](docs/images/1759437216984.png)  

価格を追加  
Name: `price`  
DisplayName: `価格`  
Type: `Integer`  
![alt text](docs/images/1759437809372.png)  

商品カテゴリを追加  
Name: `productCategory`  
DisplayName: `商品カテゴリ`  
Type: `Reference`  
参照エンティティ: `tutorial.product.ProductCategory`  
![alt text](docs/images/1759437952568.png)  

Save ※忘れずに！  
![alt text](docs/images/1759438006701.png)  

#### Entityの検索・編集用のGEM画面

ホームに戻って表示を更新すると追加した商品カテゴリと商品が表示される。  
![alt text](docs/images/1759438231816.png)  

商品カテゴリに以下を新規登録  
![alt text](docs/images/1759438812668.png)  
![alt text](docs/images/1759438368731.png)  

書籍を登録
![alt text](docs/images/1759438489584.png)  
![alt text](docs/images/1759438523853.png)  

親カテゴリに「書籍」を持つ「コンピュータ・IT」カテゴリを登録  
![alt text](docs/images/1759438649495.png)  
![alt text](docs/images/1759438670489.png)  
![alt text](docs/images/1759438687905.png)  
![alt text](docs/images/1759438709841.png)  
![alt text](docs/images/1759438721068.png)  

全て登録後  
![alt text](docs/images/1759438938695.png)  

商品に以下を新規登録  
![alt text](docs/images/1759439064900.png)  

全て登録後  
![alt text](docs/images/1759439195023.png)  




























