# ユーザ入力のマッピング(Data Bind)

## 概要
* ドメインオブジェクトに画面とのマッピングの関心事を持ち込まないために、Direct Field Accessを採用する

  Direct Field Access ：ドメインオブジェクトの値フィールド（文字列、数値型、日付型、列挙型、コレクション型）にフレームワークが直接Bindする(getter/setterは不要)
* プレゼンテーション層の `@Controller`クラスが、ドメインオブジェクトへのData Bindingを実行する
* 入力された文字列データを、適切に型変換してBindする
* バリデーションは、ドメインオブジェクトにBean Balidationを宣言し、`@Controller`のリクエストハンドラメソッドがBinding時に実行する

## Web Data Bindingの設定
`@ControllerAdvice`で、バインディングの動作を設定する
* `binder.initDirectFieldAccess` ダイレクトフィールドアクセスの指定

  `getter/setter`を使わずに、Spring MVCの`WebDataBinder`が、ドメインオブジェクトのフィールドを直接アクセスする

  業務ロジックを記述するドメインオブジェクトでは、バインディングのための`getter/setter`は、ノイズになるので記述しないようにする

  フィールド値を`public`にアクセスする`getter/setter`は、オブジェクトの設計として好ましくない。
  メソッドは、単にフィールドにアクセスするのではなく、判断／加工／計算のロジックを持つこと
* アクセスの制御

  `binder.setAllowedFields()/setDisallowedFields()`で、フィールドを保護する
### Data Binding の初期設定
``` java
@ControllerAdvice
public class BaseControllerAdvice {

    private static final String[] allowFields ;
    private static final String[] disallowFields;

    static {
        allowFields = new String[] {
                "to be specified",
        };

        disallowFields = new String[] {
                "protected*",
        };
    }

    @InitBinder
    public void initBinder(WebDataBinder binder) {
        binder.initDirectFieldAccess();
        binder.setAllowedFields(allowFields);
        binder.setDisallowedFields(disallowFields);

        binder.registerCustomEditor(String.class, new StringTrimmerEditor(false));
    }
}
```
### 各コントローラでのフィールドへのアクセス制限
``` java
@Controller
@RequestMapping("user/register")
@SessionAttributes({"user"})
class RegisterController {

    private static final String[] accept =
            {
                    "identifier.value",
                    "name.value",

                    "dateOfBirth.value",
                    "gender.value",
                    "phoneNumber.value",
            };

    @InitBinder
    public void initBinder(WebDataBinder binder) {
        binder.setAllowedFields(accept);
    }

    ...
}
```

## 型変換

ユーザ入力(HTTP リクエスト)では、すべてのデータは文字列表現になっている。

これを、適切な型に変換する。

### 文字列(String型)への変換

* 前後の空白は削除する(Trimming)
* 長さゼロの文字列は、nullではなく、長さゼロの文字列とする
* `@InitBinder`で、以下を設定する
``` java
    binder.registerCustomEditor(String.class, new StringTrimmerEditor(false));
```

### 数値（Number型）への変換

* BigDecimal, Integer など
* 数値に変換できる文字列であれば、特に指定は不要（自動で型変換）
* 長さがゼロの場合は、null が設定される
* 数値に変換できない文字列は、typeMismatchを起こす( messages.properties と messages_ja.propertiesでユーザにやさしいメッセージを設定できる
```
# Errors [Type]
typeMismatch.java.math.BigDecimal=数字を入力して下さい。
typeMismatch.java.time.LocalDate=日付を入力して下さい。
```
### 日付

* Spring の`@DateTimeFormat`で文字列表現から明示的に変換する
* 長さゼロの文字列の場合、null　に設定される
* 変換できない場合は、typeMismath エラー

``` java
 @DateTimeFormat(iso = DateTimeFormat.ISO.DATE)
    LocalDate value ;
```
### 値の検証(Validation)

* `@Controller`のリクエストハンドラメソッド（`@GetMapping/@PostMapping`)で、モデルオブジェクトにバインドする

  `@ModleAttibute("user") User user` : User 型のオブジェクト user をModel に追加
* `@Validated` : User型に宣言された Bean Validation に基づいて入力値の検証
* 値に不正があれば(`bindingResult.hasErrors()`)、入力フォームを再表示
* 値に不正がある場合のUserオブジェクトの状態は２通りある
    * 型変換エラー（TypeMismatchException)の場合、その値のバインドは行われなず初期値のまま。
    * BeanValidationによって不正が検出された場合、その値はUserオブジェクトにバインドされる

``` java
    @PostMapping
    String validate(@Validated @ModelAttribute("user") User user,
                    BindingResult result) {
        if (result.hasErrors()) return "user/register/form";

        return "user/register/confirm";
    }
```