# ステートレスページでの AJAX Behavior

### 1.StatelessAjaxFormSubmitBehavior
ステートレスの AjaxFormSubmitBehavior である
org.yipuran.wicketcustom.stateless.behaviors.StatelessAjaxFormSubmitBehavior に、
**SerializableConsumer** を渡せる onSubmit が用意されている。
```java
public static StatelessAjaxFormSubmitBehavior onSubmit(String eventName
                            , SerializableConsumer<AjaxRequestTarget> onSubmit)
```

**org.yipuran.wicketcustom.function.SerialThrowableConsumer** を利用して
ステートレスページで AJAX の behavior を実行可能とする。
```java
queue(new Button("submit").add(StatelessAjaxFormSubmitBehavior.onSubmit("click", SerialThrowableConsumer.of(t->{
   feedbackError_flg = false;
   String login = loginname_Field.getModelObject();
   String passwd = passwd_Field.getModelObject();
   if (passwd==null || login==null){
      throw new RuntimeException("NULL exists");
  }
  // OK
}, (t, x)->{
    feedbackError_flg = true;
    feedback.error("エラー");
    t.add(feedback);
}))));
```
**StatelessAjaxEventBehavior**
**StatelessAjaxFormComponentUpdatingBehavior**
**StatelessOnChangeAjaxBehavior**
にも同様の static メソッドが用意されている
