# "tag" vs "annotation"

`@example`のような`@`を伴った記法は「**タグ**」または「**アノテーション**」と呼ばれます。これらは似たものですが、違った特徴があります。

## DocComment

DocCommentはクラス・関数・メソッド・プロパティなどに記述することができる**特殊な**コメントです。通常のブロックコメントは `/* … */` ですが、DocCommentは必ず `/** … */` です。

 * [`ReflectionClass::getDocComment()`](http://php.net/manual/ja/reflectionclass.getdoccomment.php)
 * [`ReflectionClassConstant::getDocComment`](http://php.net/manual/ja/reflectionclassconstant.getdoccomment.php)
 * [`ReflectionFunctionAbstract::getDocComment`](http://php.net/manual/ja/reflectionfunctionabstract.getdoccomment.php)
 * [`ReflectionProperty::getDocComment`](http://php.net/manual/ja/reflectionproperty.getdoccomment.php)

```php
<?php

// This is NOT DocComment
class A {}

/*
 * This is NOT DocComment
 */
class B {}

/**
 * This is DocComment!!!!
 */
class C {}


$a = new ReflectionClass(A::class);
var_dump($a->getDocComment());
// => bool(false)

$b = new ReflectionClass(B::class);
var_dump($b->getDocComment());
// => bool(false)

$c = new ReflectionClass(C::class);
var_dump($c->getDocComment());
// => string(33) "/**
//  * This is DocComment!!!!
//  */"
```

## annotation

```php
/**
 * @Annotation
 * @Target("CLASS")
 */
```

アノテーションは主にDoctrineによって導入されました。それは括弧`()`を伴った複雑な式を含むことがあります。アノテーションは典型的には大文字アルファベットとバックスラッシュ`\`から構成されるので、タグとは少し違った特徴があります。

Doctrineによる定義は[Doctrine Annotations](http://docs.doctrine-project.org/projects/doctrine-common/en/latest/reference/annotations.html)にあります。パーサーの実装は[doctrine/annotations: Annotations Docblock Parser](https://github.com/doctrine/annotations)です。

## tag

```php
/**
 * @deprecated
 * @license MIT
 */
```

タグの文法はアノテーションに比べて*比較的*単純です。トークンは基本的にスペース` `で分割されるので、構文解析は基本的に容易です。 (ただし、それぞれのタグに固有の癖に対処しなければいけません)

# List of implemetations

## phpDocumentor

これらのタグは[List of tags](https://docs.phpdoc.org/guides/docblocks.html#list-of-tags)と[Tag reference](https://docs.phpdoc.org/references/phpdoc/tags/index.html)で定義されます。

 * `@api`
 * `@author`
 * `@category`
 * `@copyright`
 * `@deprecated`
 * `@example`
 * `@filesource`
 * `@global`
 * `@ignore`
 * `@internal`
 * `@license`
 * `@link`
 * `@method`
 * `@package`
 * `@param`
 * `@property`
 * `@property-read`
 * `@property-write`
 * `@return`
 * `@see`
 * `@since`
 * `@source`
 * `@subpackage`
 * `@throws`
 * `@todo`
 * `@uses` and `@used-by`
 * `@var`
 * `@version`

## Phan

これらのタグは[Annotating Your Source Code · phan/phan Wiki](https://github.com/phan/phan/wiki/Annotating-Your-Source-Code)で定義されます。

 * `@var`
 * `@param`
 * `@return`
 * `@method`
 * `@deprecated`
 * `@internal`
 * `@suppress`
 * `@property`
 * `@override`
 * `@phan-closure-scope`

## PhpStorm

独自実装されたこれらのタグは統一された文書がないので、完全なリストはありません。

 * [`@mixin`](https://youtrack.jetbrains.com/issue/WI-1730)
 * [`@noinspection`](https://youtrack.jetbrains.com/issue/WI-5784)
   * Phanの `@suppress` に似ますが、書ける引数は(当然)異なります
   * https://gist.github.com/discordier/ed4b9cba14652e7212f5#file-gistfile1-txt-L97

## PHPUnit

これらのタグは[PHPUnit Manual – Appendix B. Annotations](https://phpunit.de/manual/current/en/appendixes.annotations.html)で定義されます。

 * `@author`
 * `@after`
 * `@afterClass`
 * `@backupGlobals`
 * `@backupStaticAttributes`
 * `@before`
 * `@beforeClass`
 * `@codeCoverageIgnore*`
 * `@covers`
 * `@coversDefaultClass`
 * `@coversNothing`
 * `@dataProvider`
 * `@depends`
 * `@expectedException`
 * `@expectedExceptionCode`
 * `@expectedExceptionMessage`
 * `@expectedExceptionMessageRegExp`
 * `@group`
 * `@large`
 * `@medium`
 * `@preserveGlobalState`
 * `@requires`
 * `@runTestsInSeparateProcesses`
 * `@runInSeparateProcess`
 * `@small`
 * `@test`
 * `@testdox`
 * `@ticket`
 * `@uses`

## PHP CodeSniffer (`phpcs`)

phpcsの検査から除外されるためのコメント表記です。ただし、DocCommentではなく、通常のコメントに記述します。これらの表記は[Advanced Usage · squizlabs/PHP_CodeSniffer Wiki](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Advanced-Usage)に記載されます。

 * `@codingStandardsIgnoreFile`
 * `@codingStandardsIgnoreStart` and `@codingStandardsIgnoreEnd`
 * `@codingStandardsIgnoreLine`
