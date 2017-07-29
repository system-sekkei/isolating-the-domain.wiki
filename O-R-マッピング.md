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
String|文字列型|
数値型|数値型
LocalDate/LocalTime|DATE/TIME
列挙型(enum)|文字列型|enumの`name()/valueOf()`で変換

# SQL MapperのNULL値の扱い
* SELECT のカラムの値が null の場合、SQL Mapperは、マッピングをしない
* 値オブジェクトが存在する場合、値フィールドは既定値のままになる
* オブジェクトが存在しない場合、値オブジェクトを生成しない

## 実装例

``` xml
    <resultMap id="user" type="example.domain.model.user.User">
        <id property="identifier.value" column="user_id"/>
        <result property="name.value" column="name"/>
    </resultMap>

    <select id="findBy" resultMap="user">
        SELECT user_id, name
        FROM users
        WHERE user_id = #{identifier.value}
    </select>

```

## コレクション型のフィールド
* （暫定）
* ドメインオブジェクトのフィールドがコレクション型（配列、List、Setなど）の場合、個別にSELECTを行い、データソース層で組み立てる
