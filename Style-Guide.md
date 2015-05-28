# Style Guide
DITでのスタイルガイドです。DITのリポジトリへpushする際は必ず以下の規約に従ってください。

## HTML
[Google HTML/CSS Style Guide](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml#Indentation)に準拠します。

見づらいので、[Google HTML/CSS Style Guide まとめ](http://qiita.com/Sugima/items/785644372397595644ba)を参照すると良いでしょう。

## CSS
[Google HTML/CSS Style Guide](http://google-styleguide.googlecode.com/svn/trunk/htmlcssguide.xml#Indentation)に準拠します。

ただし、CSSのプロパティの並び順は以下のようにしてください:

```css
.selector {
  position: absolute;
  top: 0;
  left: 0;

  display: block;
  margin: 0;
  padding: 0;
  width: 100px;
  height: 100px;
  border: 1px solid #000;

  background: #fff;
  color: #000;

  /* 以下アルファベット順 */
}

```

## JavaScript
[Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript/tree/master/es5)に準拠します。

## 支援鶴
* [JSCS](http://jscs.info/) — JavaScript Code Style