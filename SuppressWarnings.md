# SuppressWarnings
我们在写一些接口的时候，有些变量的作用范围是不确定的，但AS会根据你代码中对该变量的使用情况来对你进行**黄色**警告。

引入一个SuppressWarnings 注解。

简介：java.lang.SuppressWarnings是J2SE5.0中标准的Annotation之一。可以标注在类、字段、方法、参数、构造方法，以及局部变量上。
作用：告诉编译器忽略指定的警告，不用在编译完成后出现警告信息。

@SuppressWarnings() 的作用是告诉编译器对被注解的作用域内部警告保持静默。
全部： @SuppressWarnings(“all”)
简写： @SuppressWarnings(value={“deprecation”}) ，可简写为 @SuppressWarnings(“deprecation”)
多个： @SuppressWarnings({“unchecked”,“fallthrough”})

## Access can be package-private
使用@SuppressWarnings("WeakerAccess")忽略这个警告

## Constructor 'XXXX()' is never used
@SuppressWarnings("unused") 忽略一个未使用过的构造方法等

@SuppressWarnings("unchecked")//执行了未检查的转换时的警告，例如当使用集合时没有用泛型 (Generics) 来指定集合保存的类型。

@SuppressWarnings("unused")  //未使用的变量

@SuppressWarnings("resource")  //有泛型未指定类型

@SuppressWarnings("path")  //在类路径、源文件路径等中有不存在的路径时的警告

@SuppressWarnings("deprecation")  //使用了不赞成使用的类或方法时的警告

@SuppressWarnings("fallthrough") //当 Switch 程序块直接通往下一种情况而没有 break; 时的警告

@SuppressWarnings("serial")//某类实现Serializable(序列化)， 但没有定义 serialVersionUID 时的警告

@SuppressWarnings("rawtypes") //没有传递带有泛型的参数

@SuppressWarnings("finally") //任何 finally 子句不能正常完成时的警告。

@SuppressWarnings("try") // 没有catch时的警告

@SuppressWarnings("all") //所有类型的警告

// 以下是源码引用中见到的，但实际很少用到的

@SuppressWarnings("FragmentNotInstantiable")

@SuppressWarnings("ReferenceEquality")

@SuppressWarnings("WeakerAccess")

@SuppressWarnings("UnusedParameters")

@SuppressWarnings("NullableProblems")

@SuppressWarnings("SameParameterValue")

@SuppressWarnings("PointlessBitwiseExpression")


all to suppress all warnings （抑制所有警告）
boxing to suppress warnings relative to boxing/unboxing operations（抑制装箱、拆箱操作时候的警告）
cast to suppress warnings relative to cast operations （抑制映射相关的警告）
dep-ann to suppress warnings relative to deprecated annotation（抑制启用注释的警告）
deprecation to suppress warnings relative to deprecation（抑制过期方法警告）
fallthrough to suppress warnings relative to missing breaks in switch statements（抑制确在switch中缺失breaks的警告）
finally to suppress warnings relative to finally block that don’t return （抑制finally模块没有返回的警告）
hiding to suppress warnings relative to locals that hide variable（）
incomplete-switch to suppress warnings relative to missing entries in a switch statement (enum case)(忽略没有完整的switch语句)
nls to suppress warnings relative to non-nls string literals(忽略非nls格式的字符)
null to suppress warnings relative to null analysis(忽略对null的操作)
rawtypes to suppress warnings relative to un-specific types when using generics on class params(使用generics时忽略没有指定相应的类型)
restriction to suppress warnings relative to usage of discouraged or forbidden references
serial to suppress warnings relative to missing serialVersionUID field for a serializable class(忽略在serializable类中没有声明serialVersionUID变量)
static-access to suppress warnings relative to incorrect static access（抑制不正确的静态访问方式警告)
synthetic-access to suppress warnings relative to unoptimized access from inner classes（抑制子类没有按最优方法访问内部类的警告）
unchecked to suppress warnings relative to unchecked operations（抑制没有进行类型检查操作的警告）
unqualified-field-access to suppress warnings relative to field access unqualified （抑制没有权限访问的域的警告）
unused to suppress warnings relative to unused code  （抑制没被使用过的代码的警告）

终极方法@SuppressWarnings("all")

如果有多个的可以这么写 @SuppressWarnings("WeakerAccess, unused")

 @SuppressWarnings("all")
 
 
 
@SuppressWarnings("unchecked")

 
 	 @SuppressWarnings({"JavaDoc"})
 	 @SuppressWarnings({"UnusedDeclaration"})
 	 @SuppressWarnings({"UnusedParameters"})
 	 @SuppressWarnings({"FieldCanBeLocal"})
 	 @SuppressWarnings("StringEquality")
 	 @SuppressWarnings("boxing")
 	 @SuppressWarnings({"unchecked", "RawUseOfParameterizedType"})
 	 @SuppressWarnings("deprecation")
 	 @SuppressWarnings("FinalizeDoesntCallSuperFinalize")
 	 @SuppressWarnings("ThrowableInstanceNeverThrown")
 	 @SuppressWarnings("cast")
 	 @SuppressWarnings("nls")
 	 @SuppressWarnings({"unchecked","SuspiciousSystemArraycopy"})
 	 @SuppressWarnings({  "serial", "rawtypes" })
 	 @SuppressWarnings({"EmptyCatchBlock", "PointlessBooleanExpression"})
 	 @SuppressWarnings({"JavadocReference"})
 	 @SuppressWarnings("RedundantStringConstructorCall")
 	 @SuppressWarnings("PublicInnerClass")
 	 @SuppressWarnings("ConstantConditions")
 	 @SuppressWarnings("ReturnOfNull")
 	 @SuppressWarnings("SuspiciousNameCombination")
 	 @SuppressWarnings("ThrowableResultOfMethodCallIgnored")
 	 @SuppressWarnings("PackageVisibleField")
 	 @SuppressWarnings({"AssignmentToMethodParameter", "ConstantConditions"})
 	 @SuppressWarnings("ObjectToString")
 	 @SuppressWarnings("AccessOfSystemProperties")
 	 @SuppressWarnings("CloneDoesntCallSuperClone")
 	 @SuppressWarnings("CloneableClassInSecureContext")
 	 @SuppressWarnings({"PublicField"})
 	 @SuppressWarnings({"HardCodedStringLiteral"})
 	 @SuppressWarnings("SpellCheckingInspection")
 	 @SuppressWarnings("JUnitTestCaseWithNonTrivialConstructors")
 	 @SuppressWarnings("IOResourceOpenedButNotSafelyClosed")
 	 @SuppressWarnings({"MethodMayBeStatic"})
 	 @SuppressWarnings("ResultOfMethodCallIgnored")
 	 @SuppressWarnings("ForLoopReplaceableByForEach")
 	 @SuppressWarnings({  "AutoUnboxing" })
 	 @SuppressWarnings({"CallToSimpleGetterFromWithinClass"})
 	 @SuppressWarnings({"SimplifiableIfStatement"})
 	  
 	 //Local Inspections
 	 @SuppressWarnings("UndesirableClassUsage")
 	 @SuppressWarnings("FileEqualsUsage")
 	 @SuppressWarnings("GtkPreferredJComboBoxRenderer")
 	 @SuppressWarnings("UnsafeVfsRecursion")
 	 @SuppressWarnings("ConstantConditions")
 	 @SuppressWarnings("UnusedAssignment")
 	 @SuppressWarnings("NumericOverflow")
 	 @SuppressWarnings("RedundantCast")
 	 @SuppressWarnings("RedundantTypeArguments")
 	 @SuppressWarnings("RedundantArrayCreation")
 	 @SuppressWarnings("SuspiciousMethodCalls")
 	 @SuppressWarnings("LocalCanBeFinal")
 	 @SuppressWarnings("JavaDoc")
 	 @SuppressWarnings("JavadocReference")
 	 @SuppressWarnings("Deprecation")
 	 @SuppressWarnings("DeprecatedClassUsageInspection")
 	 @SuppressWarnings("EqualsAndHashcode")
 	 @SuppressWarnings("Since15")
 	 @SuppressWarnings("Dependency")
 	 @SuppressWarnings("FieldCanBeLocal")
 	 @SuppressWarnings("ParameterCanBeLocal")
 	 @SuppressWarnings("NullableProblems")
 	 @SuppressWarnings("TestOnlyProblems")
 	 @SuppressWarnings("WrongPackageStatement")
 	 @SuppressWarnings("SillyAssignment")
 	 @SuppressWarnings("RedundantThrowsDeclaration")
 	 @SuppressWarnings("AccessStaticViaInstance")
 	 @SuppressWarnings("DefaultFileTemplate")
 	 @SuppressWarnings("UnusedDeclaration")
 	 @SuppressWarnings("SuspiciousNameCombination")
 	 @SuppressWarnings("DuplicateThrows")
 	 @SuppressWarnings("FieldAccessNotGuarded")
 	 @SuppressWarnings("InstanceGuardedByStatic")
 	 @SuppressWarnings("NonFinalFieldInImmutable")
 	 @SuppressWarnings("NonFinalGuard")
 	 @SuppressWarnings("StaticGuardedByInstance")
 	 @SuppressWarnings("UnknownGuard")
 	 @SuppressWarnings("Convert2Diamond")
 	 @SuppressWarnings("Convert2Lambda")
 	 @SuppressWarnings("Anonymous2MethodRef")
 	 @SuppressWarnings("Convert2MethodRef")
 	 @SuppressWarnings("CodeBlock2Expr")
 	 @SuppressWarnings("JavacQuirks")
 	 @SuppressWarnings("MagicConstant")
 	  
 	 //Global Inspections
 	 @SuppressWarnings("WeakerAccess")
 	 @SuppressWarnings("CanBeFinal")
 	 @SuppressWarnings("UnusedParameters")
 	 @SuppressWarnings("SameParameterValue")
 	 @SuppressWarnings("UnusedReturnValue")
 	 @SuppressWarnings("SameReturnValue")
 	 @SuppressWarnings("EmptyMethod")
 	 @SuppressWarnings("RedundantThrows")
 	 @SuppressWarnings("UnnecessaryModuleDependencyInspection")
 	 @SuppressWarnings("RedundantSuppression")


