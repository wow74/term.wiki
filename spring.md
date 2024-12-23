# spring bath

## 内部構造

Job Launcher → Job → Step(Chunk, Tasklet)  
↓　　　　　　　↓　　　↓  
JobRepository


### JobRepository  
バッチの実行結果などをDBに保存する

### JobLauncher  
バッチを実行する

### Job  
バッチ処理全体。複数のStepを指定可能。

### Step  
バッチの最小単位。

### Chunk  
読み込み、加工、書き込みする際に使用
※ItemReader, ItemProcessor, ItemWriter
Chunkを使用する際はReaderとWriterは必須

コミット間隔が1だとデータ読み込み、加工、書き込みを繰り返し実行するが
2だと読み込み2回、加工2回、書き込み1回を繰り返す
これによりまとめて書き込みということができる

#### ItemReader

取得した値がnullになると処理終了となる



### Tasklet  
Chunkで実装できない機能を実装する際に使用

## scope

TaskletとChunkはBeanとしてDIコンテナに登録が必要なので、  
クラスに@Componentが必要。
また、@Scopeをクラスにつけないとスコープがシングルトンになる。  

### Job

Jobの開始から終了までインスタンスが存在  
複数Jobを実行する場合に使用  
@JobScopeを使用

### Step

Stepの開始から終了までインスタンスが存在  
複数のstepを実行したり、並列実行する場合に使用  
@StepScopeを使用

## インスタンス

### シングルトン

システム起動時にインスタンスを1つだけ生成し、使いまわすこと  
デフォルトだとシングルトンになっている。

### プロトタイプ

新しいインスタンスを都度生成する

### スコープ

インスタンスの生成・破棄のタイミング

## アノテーション

### @Component

指定のクラスをDIコンテナに登録

### @Configuration

バッチクラスに必要  
このアノテーションが付与されたクラス内で@Beanを付与するとBeanを登録可能

### @EnableBatchProcessing

バッチクラスに必要だった。
JobBuilderFactory, StepBuilderFactoryをDIするために  
使用されていたが、今は上記2つとも使用されない。

### @BeforeStep

step実行前の処理を実装できる

### @PropertySource

プロパティファイルを読み込む。
application.xml, aplication.ymlの場合はアノテーション不要

@Entity

エンティティクラスに付与。エンティティクラスと同じテーブルを参照する

## メモ

1プロジェクトにつき、1バッチにすべき。
複数バッチあると、どのバッチが定義されているかわかりにくくなる。
ビルド、テスト、デプロイなどに時間がかかる。
他のバッチが修正中だとリリースできないなど


