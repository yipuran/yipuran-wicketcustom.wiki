# 認証済ページアクセス制限
認証済でない場合、認証後一定時間を経過した場合、ページ参照になるアクションをした時にログインページ等に強制遷移させる機能<br/>
**org.apache.wicket.authorization.IAuthorizationStrategy** を実践する

### 1.AuthorizationStrategy
WebApplicarion の init() で、getSecuritySettings().setAuthorizationStrategy の実行を
org.yipuran.wicketcustom.auth.AuthorizationStrategy インスタンス生成して実行する。
```java
 // BasePage.class  : 認証チェック対象Page の基底クラス
 // LoginPage.class : 認証サインするPage のクラス
 getSecuritySettings().setAuthorizationStrategy(new AuthorizationStrategy(BasePage.class
                                                , LoginPage.class));
```
### 2.AuthSession
org.yipuran.wicketcustom.auth.AuthSession は、WebSession を継承している。
AuthSessionを継承して認証を管理する Session として WebApplication で有効にする。
AuthSessionを継承するクラスは以下のようにする。
```java
 // コンストラクタで認証済からアクセスできる有効期間を秒単位で指定する。
 // 用意するセッションクラスで認証済をセットする時に、AuthSession の setAuth() を実行する。
 // setAuth() 実行の都度、有効期間の経過時間は初期化される。
public class MySession extends AuthSession{
   public SalonSession(Request request){
     // セッション有効期限  1800秒
     super(request, 1800);
   }
   // 認証セットで AuthSession の setAutn を実行
   // このメソッドは認証処理の中で、getSession() で取得したセッションで実行
   public void setAuthId(String authid){
       setAuth();
    // 認証セット処理
   }
}
```
