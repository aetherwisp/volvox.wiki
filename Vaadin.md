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
@Route("")
public class MainView extends VerticalLayout implements HasDynamicTitle {
    ...

    @Override
    public String getPageTitle() {
        return "Page Title";
    }
}
```

#### ページタイトルの外部化
　ページタイトルを `application.yml` に定義することで外部化できます。  
　また、コマンドライン引数 `--aetherwisp.volvox.presentation.title=<タイトル>` で `application.yml` よりも優先してページタイトルを設定できます。

##### application.yml
```yml
aetherwisp:
  volvox:
    presentation:
      title: Volvox Platform
```

##### MainView.java
```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;

...

@Route("")
public class MainView extends VerticalLayout implements HasDynamicTitle {
    private final String title;

    @Autowired
    public MainView(@Value("${aetherwisp.volvox.presentation.title}" final String _title)) {
        this.title = _title;
    }

    ...

    @Override
    public String getPageTitle() {
        return "ページ名 | " + this.title;
    }
}
```