### Int
初始化
```swift
var numberA = Int.init()
var numberB = Int.init(1)
var numberC = Int.init("1abc1")
var numberD = Int.init("100")
var numberE = Int.init(numberD! * numberB)
print(numberA,numberB,numberC,numberD,numberE)
//0 1 nil Optional(100) 100
```
`init(clamping:)`钳止到最大最小值之内

`init(exactly:)`尝试创建，返回可选类型

`init(truncatingIfNeeded:)`超过数值范围是否截断，先转换为2进制超过位截断，使用低位源

`init(bitPattern:)`编译前检查，按位检查，返回自己

`init(truncating:)`针对NSNumber类型

`init(_:radix:)`将字符串转换为10进制数，radix字符串进制

`random(in:)`产生随机数

`random(in:using:)`
```swift
Int.random(in: 1..<100)
//1到100的随机数

var g = SystemRandomNumberGenerator()
let y = Int.random(in: 1...100, using: &g)
//SystemRandomNumberGenerator是随机数的种子，可以在多个线程中安全使用，并尽可能使用加密安全算法。
```
`negate()`相反数

`quotientAndRemainder(dividingBy:)`返回元组，除法返回商和余数
```swift
var a = 1_00
var (q,r) = a.quotientAndRemainder(dividingBy: 3)
print(a.quotientAndRemainder(dividingBy: 3),q,r)
//(quotient: 33, remainder: 1) 33 1
```
`isMultiple(of:)`是否为某数的倍数
```swift
var a = 1_0
print(a.isMultiple(of: 3),a.isMultiple(of: 5))
//false true
```
`addingReportingOverflow(_:)`加方法，返回元组，(和数,是否溢出)
```swift
var a = Int8(100)
print(a.addingReportingOverflow(10),a.addingReportingOverflow(100))
//(partialValue: 110, overflow: false) (partialValue: -56, overflow: true)
```
`subtractingReportingOverflow(_:)`减

`multipliedReportingOverflow(by:)`乘

`dividedReportingOverflow(by:)`除

`remainderReportingOverflow(dividingBy:)`取余

`multipliedFullWidth(by:)`乘法返回元组，溢出截断返回高位和低位的10进制数

`dividingFullWidth(_:)`被除
```swift
//(high: 1, low: 44)为300
let a:Int8 = 100
print(a.dividingFullWidth((high: 1, low: 44)))
//(quotient: 3, remainder: 0)
```
`magnitude`绝对值，不建议使用

`abs(_:)`绝对值

`signum()`如果这个值是负的，返回-1;如果是正的，返回1;否则,0。

`zero`0

`min`最小

`max`最大

`isSigned`是否有符号

```swift
print(Int8.zero,Int8.max,Int8.min,Int8.isSigned,UInt8.isSigned)
//0 127 -128 true false
```

`byteSwapped`交换字节顺序的该整数的表示形式
```swift
var a:Int16 = 1
//1 256 = 16 * 16 16777216 = 256 * 256 * 256
print(a.byteSwapped)
```
存储字节循序，小端顺序和大端顺序，系统默认小端循序`littleEndian` `bigEndian` `init(littleEndian:)` `init(bigEndian:)`
```swift
var b:Int16 = Int16(bigEndian: 100)
print(b,b.littleEndian,b.bigEndian)
print(b.byteSwapped)
/*
25600 25600 100
100
*/
```
`bitWidth`Int8:8 Int64:64 Int可用于判断系统是32位还是64位
```swift
var a:Int = 100
print(Int.bitWidth,a.bitWidth)
//64 64

```
`nonzeroBitCount`获取数值比特位非零个数

`leadingZeroBitCount`前比特位零的个数

`trailingZeroBitCount`后比特位零的个数

`words`转成Words对象

`description`转为String类型

`hashValue`获取哈希值

`customMirror`转为Mirror对象
```swift
var a:Int16 = 1583
var b = "\(a.customMirror.subjectType)"
print(b)
//Int16
```
`init(integerLiteral:)`创建一个不可变数值，不建议使用该函数，使用 `let x = 23`方式

`distance(to:)`减法
```swift
let c = Int(integerLiteral: 10)
print(c.distance(to: 14),c.distance(to: 6))
//4 -4
```

`advanced(by:)`增长，加法