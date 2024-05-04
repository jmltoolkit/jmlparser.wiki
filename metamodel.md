
## Into JML 

```mermaid
classDiagram
	class HasContract {
		<<interface>>
	}

	class ForEachStmt { 
	}

	class DoWhileStmt { 
	}

	class ForStmt { 
	}

	class WhileStmt { 
	}

	class Expression { 
		<<interface>> 
	}
	
	class BodyDeclaration { 
		<<interface>> 
	}

	class Callable { 
		<<abstract>> 
	}

    HasContract <|-- Callable
    HasContract <|-- WhileStmt
    HasContract <|-- DoWhileStmt
    HasContract <|-- ForStmt
    HasContract <|-- ForEachStmt
    HasContract <|-- BlockStmt
    BodyDeclaration <|-- Callable

    Callable <|-- Method
    Callable <|-- Constructor
    Statement <|-- BlockStmt
    BlockStmt --> Statement

    JmlContract <-- HasContract : "hasContract"

``` 
## Extension of Java Expression 

```mermaid 
classDiagram 

class JmlQuantifiedExpr {
    bound : List~Parameter~
}

class Quantifier {
   <<enumeration>>
        FORALL
        EXISTS
        NUM_OF
        MIN
        MAX
        SUM
        BSUM
        UNION
        SEQDEF
        PRODUCT
        CHOOSE
}

class JmlMultiCompareExpr {
   operators: List~Operator~
}

Expression "*" <-- JmlMultiCompareExpr


class JmlSetComprehensionExpr {
	VariableDeclarator binding
}
JmlSetComprehensionExpr --> Expression : predicate

JmlQuantifiedExpr --> Quantifier
JmlQuantifiedExpr --> Expression : terms

Expression <|-- JmlQuantifiedExpr 
Expression <|-- JmlSetComprehensionExpr 
Expression <|-- JmlMultiCompareExpr

class JmlLetExpr {
  label : SimpleName
}
JmlLetExpr --|> Expression 
JmlLetExpr --> Expression : namedTerm
``` 

JmlMultiCompareExpr "*" --> "1" JmlClauseKind
JmlMultiCompareExpr "*" --> "*" Java.Expression

class JmlMultiExprClause extends JmlClause {
        heaps : NodeList<SimpleName>
}



```mermaid
package "Java" #DDDDDD {
	abstract class Statement
	abstract class Expression
	abstract class BodyDeclaration

	abstract class Callable
	class Method extends Callable
	class Constructor extends Callable
	/'(Callable,"JML".JmlContract) . JmlContainer'/
	abstract class Type

	class BlockStmt extends Statement
	BlockStmt -> "*" Statement
}

package "JML" #DFEFEF {
interface JmlContainer {
	tags : List<String>
}

/'class Jmlish
class DefaultJmlContainer '/
abstract class JmlBodyDeclaration
enum Behavior {
    NONE
    BEHAVIOR
    NORMAL
    ABRUPT
    EXCEPTIONAL
    MODEL
    BREAK
    CONTINUE
    RETURN
}
abstract class JmlStatement extends Java.Statement, JmlContainer
class JmlBeginStmt extends JmlStatement {

}
class JmlUnreachableStmt extends JmlStatement
class JmlExpressionStmt extends JmlStatement {
	/'expression: Java.Expression'/
}
JmlExpressionStmt -> Java.Expression

class JmlGhostStmt extends JmlStatement {
	stmt : Java.Statement
}
class JmlRefiningStmt extends JmlStatement
JmlRefiningStmt -> JmlContract

class JmlLabelStmt extends JmlStatement {
	label: Java.SimpleName
}

class JmlEndStmt extends JmlStatement {}
class JmlLetExpr extends Java.Expression {
	variables: Java.VariableDeclarationExpr
	expression: Java.Expression
}
abstract class JmlClassLevel extends JmlContainer
class JmlRepresentsDeclaration extends JmlClassLevel
class JmlFieldDeclaration extends JmlClassLevel
class JmlMethodDeclaration extends JmlClassLevel
class JmlClassAccessibleDeclaration extends JmlClassLevel
class JmlClassExprDeclaration extends JmlClassLevel {
	kind : SimpleName
    name : SimpleName
    modifiers : NodeList<Modifier>
    expression : Java.Expression
    jmlTags: List<SimpleName>
}

class JmlQuantifiedExpr extends Java.Expression {
    /'private JmlBinder binder;'/
    variables : List<Java.Parameter>
    expressions : List<Java.Expression>
}

abstract class JmlClause {
	name : SimpleName
}
JmlClause ---> JmlClauseKind
enum JmlClauseKind {
    ENSURES
    ENSURES_FREE
    ENSURES_REDUNDANTLY
    REQUIRES
    REQUIRES_FREE
    REQUIRES_REDUNDANTLY
    DECREASES
    MODIFIES
    MODIFIABLE
    ASSIGNABLE
    ACCESSIBLE
    PRE
    POST
    PRE_REDUNDANTLY
    POST_REDUNDANTLY
    MAINTAINING
    MAINTAINING_REDUNDANTLY
    DECREASING
    DECREASES_REDUNDANTLY
    LOOP_INVARIANT
    LOOP_INVARIANT_FREE
    LOOP_INVARIANT_REDUNDANTLY
    MEASURED_BY
    RETURNS
    RETURNS_REDUNDANTLY
    BREAKS
    BREAKS_REDUNDANTLY
    CONTINUES
    CONTINUES_REDUNDANTLY
    OLD
    FORALL
    SIGNALS
    SIGNALS_REDUNDANTLY
    SIGNALS_ONLY
    WHEN
    WORKING_SPACE
    WORKING_SPACE_REDUNDANTLY
    CAPTURES
    CAPTURES_REDUNDANTLY
    INITIALLY
    INVARIANT_REDUNDANTLY
    INVARIANT
    ASSIGNABLE_REDUNDANTLY
    MODIFIABLE_REDUNDANTLY
    MODIFIES_REDUNDANTLY
    CALLABLE
    CALLABLE_REDUNDANTLY
    DIVERGES
    DIVERGES_REDUNDANTLY
    DURATION
    DURATION_REDUNDANTLY
    WHEN
    WHEN_REDUNDANTLY
    NONE

}

class JmlClauseIf extends JmlClause {
	then : Java.Expression
	cond : Java.Expression
}

class JmlSimpleExprClause extends JmlClause {
	/'expression : Java.Expression'/
}
JmlSimpleExprClause "*" -> "1" Java.Expression

class JmlAccessibleClause extends JmlClause
class JmlClauseLabel extends JmlClause {
	label:Java.SimpleName
	expression:Java.Expression

}

class JmlOldClause extends JmlClause {
    declarations : Java.VariableDeclarationExpr
}
class JmlCallableClause extends JmlClause {
	pre : Java.Expression
	methodCalls : List<Java.MethodCallExpr>
}
class JmlForallClause extends JmlClause {
    boundedVariables : NodeList<Parameter>
}
class JmlSignalsClause extends JmlClause {
	parameter: Java.Parameter
	expression: Java.Expression
}
class JmlSignalsOnlyClause extends JmlClause {
	type: Java.Type
}

class JmlImportDeclaration

class JmlLogicType extends Java.Type
JmlLogicType -> LogicPrimitiveType
enum LogicPrimitiveType {
	\seq
	\map
	\set
	\bigint
	\bigfloat
}

class JmlLabelExpr extends Java.Expression
abstract class JmlBodyDeclaration extends Java.BodyDeclaration

class JmlContract extends JmlContainer {
	/'type : ContractType'/
	name : Java.SimpleName
	modifiers : List<Modifier>
}
JmlContract "1" --> "*" JmlContract
JmlContract "1" --> "*" JmlClause
JmlContract -> ContractType

enum ContractType{
	METHOD
	LAMBDA
	LOOP
	LOOP_INV
	STATEMENT
	BLOCK
}
JmlContract -> Behavior

enum JmlStmtKind {
	ASSERT
	ASSERT_REDUNDANTLY
	ASSUME
	ASSUME_REDUNDANTLY
	HENCE_BY
	HENCE_BY_REDUNDANTLY
	SET
}

JmlExpressionStmt -> JmlStmtKind

}

Java.Callable "+ contracts 1" -> "0..*" JML.JmlContract

Java.BlockStmt "+ contracts 1" -> "*" JML.JmlContract

```
