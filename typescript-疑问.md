#### typescript 中如何处理构造函数类型？可以去判断么？
无法判断。只能用class来实现。

#### typescript 中的protected会处理成js中的什么？
实际上protected在js中没有体现。它只在ts中有体现。

#### ts中 `type a = b | c | d` 语法？
这个语法常被用来提供 可辨识联合（Discriminated Unions）。一组相似但又可区分的类型，通过类型中的某个核心属性来进行区分。如下: 
<blockquote>
interface Square {
    kind: "square";
    size: number;
}
interface Rectangle {
    kind: "rectangle";
    width: number;
    height: number;
}
interface Circle {
    kind: "circle";
    radius: number;
}
type Shape = Square | Rectangle | Circle;
function area(s: Shape) {
    switch (s.kind) {
        case "square": return s.size * s.size;
        case "rectangle": return s.height * s.width;
        case "circle": return Math.PI * s.radius ** 2;
    }
}
</blockquote>