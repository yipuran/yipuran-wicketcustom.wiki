# URLパラメータ指定無効化およびページバージョン番号無効化
WicketページのブラウザＵＲＬパラメータを指定できなくすることと、Wicketセッションのページ管理の為にURLに付けられる”？”＋「ページバージョン番号」を無くす。
### (注意)ＵＲＬパラメータを指定できない指定をした場合は、
```java
getRequestCycle().getRequest().getQueryParameters()
による IRequestPatameters からの取得は不可能になる。
```
## 1. NoParamsPageParametersEncoder
org.yipuran.wicketcustom.NoParamsPageParametersEncoder を WebApplication の init() で MountedMapper として呼び出すことで該当ページのＵＲＬパラメータを無効化する
### 例
WebApplication の init()
```java
mount(new MountedMapper("/foo", FooPage.class, new NoParamsPageParametersEncoder()));
```
呼出し側、インスタンス生成で渡す
```java
queue(new Button("foo Page").add(AjaxEventBehavior.onEvent("click", t->{
  PageParameters parameters = new PageParameters();
  parameters.add("a", 10);
  parameters.add("b", "Hello");
  setResponsePage(new FooPage(parameters));
})));
```
遷移先、コンストラクタから取得
```java
public class FooPage extends WebPage implements IRequestablePage{
  public FooPage(PageParameters parameters){
     int a = Optional.ofNullable(parameters.get("a").toOptionalInteger())
     .map(e->e.intValue()).orElse(0);
     String b = parameters.get("b").toOptionalString();
```
## ２. NoVersionMapper
WebApplocation の init() の中で各々の WebPage に対して指定する。
### 例
```java
 getRootRequestMapperAsCompound().add(new NoVersionMapper("/", HomePage.class));
```
