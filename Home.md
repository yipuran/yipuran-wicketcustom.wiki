### PageParameters を使用してもURLにパラメータを着かないようにする。
**org.yipuran.wicketcustom.NoParamsPageParametersEncoder** を使用してWebApplication で Wikcet の MountedMapper によるmount をする。

```java
mount(new MountedMapper("/foo", FooPage.class, new NoParamsPageParametersEncoder()));
```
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
