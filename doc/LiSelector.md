### 查询映射器

条件值请传入原始数据，不要预先调用 `addslashes()`。`getSql()`、`getWhere()`
对标量和 IN 数组中的字符串统一使用反斜杠转义，返回结构保持不变。
这些方法仍输出 SQL 字符串，依赖数据库支持反斜杠转义和双引号字符串；
不适用于开启 `NO_BACKSLASH_ESCAPES` 或 `ANSI_QUOTES` 的模式。
字段名、表别名及 `getWhere()` 的逻辑连接符应来自程序定义，不应直接使用外部输入。

#### 1. 基础类(查询模型)

````php
use  \Lit\Utils\LiSelector;

/**
 * 查询构造器
 * @property TestSelector $book_id
 * @property TestSelector $book_name
 * @property TestSelector $status
 * @property TestSelector $age
 */
class TestSelector extends LiSelector
{
    protected $book_id;
    protected $book_name;
    protected $status;
    protected $age;

}

````

#### 2. 构建查询器

````php
$liSelector = new TestSelector();
$liSelector->book_id->notEqual(2);
$liSelector->book_name->equal("str");
//$liSelector->status->lessThan(20);
//$liSelector->status->greaterEqual(0);
//$liSelector->age->between(10, 20);
//$liSelector->age->in(["1", "2", "3"]);

var_dump($liSelector->getCondition()); //获取构建条件
//array(2) {
//  [0]=>
//  array(3) {
//    [0]=>
//    string(7) "book_id"
//    [1]=>
//    string(2) "<>"
//    [2]=>
//    int(2)
//  }
//  [1]=>
//  array(3) {
//    [0]=>
//    string(9) "book_name"
//    [1]=>
//    string(1) "="
//    [2]=>
//    string(3) "str"
//  }
//}
var_dump($liSelector->getSql()); //获取构建条件生成的SQL
//array(2) {
//  [0]=>
//  string(16) "`book_id` <> "2""
//  [1]=>
//  string(19) "`book_name` = "str""
//}
````

#### 3. 通过数组构建查询器

````php
try {
    $mySelector = new TestSelector([
        ["book_id", ">", 1],
        ["book_name", "=", "哈哈"]
    ]);
    
    var_dump($mySelector->getCondition());
//    array(2) {
//      [0]=>
//      array(3) {
//        [0]=>
//        string(7) "book_id"
//        [1]=>
//        string(1) ">"
//        [2]=>
//        int(1)
//      }
//      [1]=>
//      array(3) {
//        [0]=>
//        string(9) "book_name"
//        [1]=>
//        string(1) "="
//        [2]=>
//        string(6) "哈哈"
//      }
//    }
    var_dump($mySelector->getSql());
//    array(2) {
//      [0]=>
//      string(15) "`book_id` > "1""
//      [1]=>
//      string(22) "`book_name` = "哈哈""
//    }
} catch (\Exception $exception) {
    var_dump($exception);
}
````
