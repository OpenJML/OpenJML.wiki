When adding keywords to the Scanner, remember to add them to Parser.consumeToken(int type).   
Normally, it will be added to the section that pushes the token's starting position on the intStack. 
    
    identifier stacks
        protected int identifierLengthPtr;
        protected int[] identifierLengthStack;
        protected long[] identifierPositionStack; // indexed by identifierPtr;
        protected int identifierPtr;
        protected char[][] identifierStack;       // indexed by identifierPtr;
    integer stack
        protected int intPtr;
        protected int[] intStack;
    
    real block stack
        protected int realBlockPtr;
        protected int[] realBlockStack;
    
    ast node stacks
        protected int astLengthPtr;
        protected int[] astLengthStack;
        protected int astPtr;
        protected ASTNode[] astStack = new ASTNode[AstStackIncrement];
    
    expression stacks
        protected int expressionLengthPtr;
        protected int[] expressionLengthStack;
        protected int expressionPtr;
        protected Expression[] expressionStack = new Expression[ExpressionStackIncrement];
    
    generics stacks
        protected int genericsIdentifiersLengthPtr;
        protected int[] genericsIdentifiersLengthStack = new int[GenericsStackIncrement];
        protected int genericsLengthPtr;
        protected int[] genericsLengthStack = new int[GenericsStackIncrement];
        protected int genericsPtr;
        protected ASTNode[] genericsStack = new ASTNode[GenericsStackIncrement];
    
    token stack
        protected int[] stack = new int[StackIncrement];
        protected int stateStackTop;
    
