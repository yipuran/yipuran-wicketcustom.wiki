
---
##### [DropDownChoice IChoiceRenderer を簡潔に](dropchoice)
##### [URLパラメータ整理（パラメータ隠蔽、ページバージョン番号）](urlnoparam)
##### [認証済ページアクセス制限](authpage)
##### [ステートレスページでAJAX-Behavior](stateless)
---
### AJAXDownload でダウンロードリンクの例
Ｅｘｃｅｌ生成出力
```java
final AJAXDownload excelDownload = AJAXDownload.of(out->{

   // out = java.io.OutputStream に Excel出力する処理

}, ()->"application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
, ()->"out.xls");

queue(new AjaxLink<Void>("exceldownload"){
   @Override
   public void onClick(AjaxRequestTarget target){
      excelDownload.callBackDownload(target);
   }
}.add(excelDownload));
```

### SerialThrowableConsumer 例外捕捉するシリアライズな Consumer
AjaxFormSubmitBehavior.onSubmit 等、例外捕捉するシリアライズな Consumerを必要とするケースで使用する。

```java
queue(new Button("send").add(AjaxFormSubmitBehavior.onSubmit("click", SerialAndThrowableConsumer.of(t->{
   // t = AjaxRequestTarget
   label.setDefaultModelObject(infield.getValue());
   t.add(response);
}, (t, ex)->{
   t.add(response);
}))));
```
### ClickLink  ：Link onClick を簡潔に記述するための SerializableConsumer
#### org.yipuran.wicketcustom.ClickLink&lt;T&gt;
```html
<a wicket:id="back" href="#">To HomePage</a>
```
Java code
```java
queue(ClickLink.bind("back", id->setResponsePage(HomePage.class)));
```
id is wicket component ID
