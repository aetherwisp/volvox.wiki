# Vaadin
## Routing and Navigation
### ページタイトル
　ページタイトルを設定するには以下の２つの方法があります。  
1. `@PageTitle` アノテーション
1. `HasDynamicTitle` インタフェース

#### @PageTitle
　コンポーネントクラスにアノテーションを付与するだけでページタイトルを設定できます。
```java
@Route("")
@PageTitle("Page Title")
public class MainView extends VerticalLayout {
    ...
}
```

#### HasDynamicTitle
　コンポーネントクラスに `HasDynamicTitle` インターフェースを実装することでページタイトルを設定できます。  
　この場合は実行時に Java からタイトルを変更できます。
```java
@Route("dashboard")
public class MainView extends VerticalLayout implements HasDynamicTitle {
    ...

    @Override
    public String getPageTitle() {
        return "Page Title";
    }
}
```
