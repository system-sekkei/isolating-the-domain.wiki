# オブジェクトとデータベースのマッピング

## 概要

* データソース層のクラス(`@Repository`)で、データベースとオブジェクトのマッピングを行う
* マッピングは、MyBatis SQL Mapper を使う

　SQL Mapperは、SQLを記述し、SQLとオブジェクトのマッピングルールも明示的に記述する方式
  SQLの実行内容、オブジェクトとのマッピングルールが透明なため、動作の確認や修正がやりやすい

* SQL Mapper は、オブジェクトのフィールドをフレームワークが直接アクセスする

  Spring MVC Data Bindingの Direct Field Access と同じ方式で指定できる 

* Javaのデータ型とデータベースのデータ型を自動で変換する

Java|データベース|備考
-|-|-
String|varchar2|
数値型|数値型
LocalDate/LocalTime|DATE/TIME

