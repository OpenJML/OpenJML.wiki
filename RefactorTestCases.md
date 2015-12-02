# Refactor Test Cases

This is a list of test cases for the various combinations of refactoring 

## Test Cases

**ref**
**specification**
**visibility**
**super**
**sub**
**refactor**
**notes**

1
precondition
public
interface
interface
pull-up
see testcase/pullup/precond/iface/iface/package.html 

2
precondition
public
interface
interface
push-down
_note 4_

3
precondition
public
interface
class
pull-up
see testcase/pullup/precond/iface/clazz/package.html 

4
precondition
public
interface
class
push-down
_note 4_

5
precondition
public
class
interface
pull-up
_impossible 1_

6
precondition
public
class
interface
push-down
_impossible 1_

7
precondition
public
class
class
pull-up 

8
precondition
public
class
class
push-down
_note 4_

9
precondition
private
interface
interface
pull-up
_impossible 2, 5_

10
precondition
private
interface
interface
push-down
_impossible 2, 5_

11
precondition
private
interface
class
pull-up
_impossible 1, 2_

12
precondition
private
interface
class
push-down
_impossible 2, 5_

13
precondition
private
class
interface
pull-up
_impossible 1_

14
precondition
private
class
interface
push-down
_impossible 1, 2_

15
precondition
private
class
class
pull-up
_impossible 2_

16
precondition
private
class
class
push-down
_impossible 2_

17
precondition
protected
interface
interface
pull-up
_impossible 5_

18
precondition
protected
interface
interface
push-down
_impossible 5_

19
precondition
protected
interface
class
pull-up 

20
precondition
protected
interface
class
push-down
_impossible 5_

21
precondition
protected
class
interface
pull-up
_impossible 1_

22
precondition
protected
class
interface
push-down
_impossible 1_

23
precondition
protected
class
class
pull-up 

24
precondition
protected
class
class
push-down
_note 4_

25
precondition
package
interface
interface
pull-up 

26
precondition
package
interface
interface
push-down
_impossible 5_

27
precondition
package
interface
class
pull-up 

28
precondition
package
interface
class
push-down
_impossible 5_

29
precondition
package
class
interface
pull-up
_impossible 1_

30
precondition
package
class
interface
push-down
_impossible 1_

31
precondition
package
class
class
pull-up 

32
precondition
package
class
class
push-down
_note 4_

33
postcondition
public
interface
interface
pull-up
see testcase/pullup/postcond/iface/iface/package.html 

34
postcondition
public
interface
interface
push-down
see testcase/pushdown/postcond/iface/iface/package.html 

35
postcondition
public
interface
class
pull-up
see testcase/pullup/postcond/iface/clazz/package.html 

36
postcondition
public
interface
class
push-down
see testcase/pushdown/postcond/iface/clazz/package.html | 

37
postcondition
public
class
interface
pull-up
_impossible 1_

38
postcondition
public
class
interface
push-down
_impossible 1_

39
postcondition
public
class
class
pull-up 

40
postcondition
public
class
class
push-down 

41
postcondition
private
interface
interface
pull-up
_impossible 2, 5_

42
postcondition
private
interface
interface
push-down
_impossible 2, 5_

43
postcondition
private
interface
class
pull-up
_impossible 2_

44
postcondition
private
interface
class
push-down
_impossible 2, 5_

45
postcondition
private
class
interface
pull-up
_impossible 1, 2_

46
postcondition
private
class
interface
push-down
_impossible 1, 2_

47
postcondition
private
class
class
pull-up
_impossible 2_

48
postcondition
private
class
class
push-down
_impossible 2_

49
postcondition
protected
interface
interface
pull-up 

50
postcondition
protected
interface
interface
push-down 

51
postcondition
protected
interface
class
pull-up 

52
postcondition
protected
interface
class
push-down
_impossible 5_

53
postcondition
protected
class
interface
pull-up
_impossible 1_

54
postcondition
protected
class
interface
push-down
_impossible 1_

55
postcondition
protected
class
class
pull-up 

56
postcondition
protected
class
class
push-down 

57
postcondition
package
interface
interface
pull-up 

58
postcondition
package
interface
interface
push-down 

59
postcondition
package
interface
class
pull-up 

60
postcondition
package
interface
class
push-down
_impossible 5_

61
postcondition
package
class
interface
pull-up
_impossible 1_

62
postcondition
package
class
interface
push-down
_impossible 1_

63
postcondition
package
class
class
pull-up 

64
postcondition
package
class
class
push-down 

65
invariant
public
interface
interface
pull-up
see testcase/pullup/invariant/iface/iface/package.html 

66
invariant
public
interface
interface
push-down
see testcase/pushdown/invariant/iface/iface/package.html 

67
invariant
public
interface
class
pull-up
see testcase/pullup/invariant/iface/clazz/package.html 

68
invariant
public
interface
class
push-down
see testcase/pushdown/invariant/iface/clazz/package.html 

69
invariant
public
class
interface
pull-up
_impossible 1_

70
invariant
public
class
interface
push-down
_impossible 1_

71
invariant
public
class
class
pull-up 

72
invariant
public
class
class
push-down 

73
invariant
private
interface
interface
pull-up
_impossible 5_

74
invariant
private
interface
interface
push-down
_impossible 5_

75
invariant
private
interface
class
pull-up 

76
invariant
private
interface
class
push-down
_impossible 5_

77
invariant
private
class
interface
pull-up
_impossible 1_

78
invariant
private
class
interface
push-down
_impossible 1_

79
invariant
private
class
class
pull-up 

80
invariant
private
class
class
push-down 

81
invariant
protected
interface
interface
pull-up 

82
invariant
protected
interface
interface
push-down 

83
invariant
protected
interface
class
pull-up 

84
invariant
protected
interface
class
push-down
_impossible 5_

85
invariant
protected
class
interface
pull-up
_impossible 1_

86
invariant
protected
class
interface
push-down
_impossible 1_

87
invariant
protected
class
class
pull-up 

88
invariant
protected
class
class
push-down 

89
invariant
package
interface
interface
pull-up 

90
invariant
package
interface
interface
push-down 

91
invariant
package
interface
class
pull-up 

92
invariant
package
interface
class
push-down
_impossible 5_

93
invariant
package
class
interface
pull-up
_impossible 1_

94
invariant
package
class
interface
push-down
_impossible 1_

95
invariant
package
class
class
pull-up 

96
invariant
package
class
class
push-down 

97
model method
public
interface
interface
pull-up 

98
model method
public
interface
interface
push-down 

99
model method
public
interface
class
pull-up 

100
model method
public
interface
class
push-down
_impossible 5_

101
model method
public
class
interface
pull-up
_impossible 1_

102
model method
public
class
interface
push-down
_impossible 1_

103
model method
public
class
class
pull-up 

104
model method
public
class
class
push-down 

105
model method
private
interface
interface
pull-up
_impossible 3, 5_

106
model method
private
interface
interface
push-down
_impossible 3, 5_

107
model method
private
interface
class
pull-up
_impossible 3_

108
model method
private
interface
class
push-down
_impossible 3, 5_

109
model method
private
class
interface
pull-up
_impossible 1, 3_

110
model method
private
class
interface
push-down
_impossible 1, 3_

111
model method
private
class
class
pull-up
_impossible 3_

112
model method
private
class
class
push-down
_impossible 3_

113
model method
protected
interface
interface
pull-up 

114
model method
protected
interface
interface
push-down 

115
model method
protected
interface
class
pull-up 

116
model method
protected
interface
class
push-down
_impossible 5_

117
model method
protected
class
interface
pull-up
_impossible 1_

118
model method
protected
class
interface
push-down
_impossible 1_

119
model method
protected
class
class
pull-up 

120
model method
protected
class
class
push-down 

121
model method
package
interface
interface
pull-up 

122
model method
package
interface
interface
push-down 

123
model method
package
interface
class
pull-up 

124
model method
package
interface
class
push-down
_impossible 5_

125
model method
package
class
interface
pull-up
_impossible 1_

126
model method
package
class
interface
push-down
_impossible 1_

127
model method
package
class
class
pull-up 

128
model method
package
class
class
push-down 

### Notes

  1. An interface cannot extend a class 
  2. Private methods cannot be overridden, so cannot pull-up or push-down their preconditions or postconditions 
  3. Private model methods make no sense 
  4. Pushing down a precondition breaks LSP, performing this refactoring forces the introduction of non-behavious inheritance 
  5. Interfaces only support public methods and fields 

## Explaination

An explination of the heading for the various refactorings 

### specification

These are the type of specifications that the refactoring operations will work on. 

  * precondition 
  * postcondition 
  * invariant 
  * model method 

### visibility

The visibility of the specification being refactored, some operations will require a change of visibility. 

  * public 
  * private 
  * protected 
  * package 

### scope

The scope of the specification. The majority of specifications are at the instance level. Operations on static specifications will be explored separately. 

  * static 
  * instance 

### source and target

The source and target type of the refactoring operation. 

  * interface 
  * abstract class - is mentioned for completeness however all operations are the same as for class 
  * class 

### operation

The refactoring operation. 

  * pull-up 
  * push-down 
