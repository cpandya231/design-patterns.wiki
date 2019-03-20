# Introduction

* In software engineering, a design pattern is a coding practice which should be followed if a particular type of problem occurs. For example, how will you create a program that can create an immutable class? Now there are many different ways to do that.Let's check one of these approach,

* One way to create an immutable class is by making all the member variables as final as shown below,
`class TestClass {                           
    private  final int id;                  
    private final  String name;             
                                            
    public TestClass(int id, String name) { 
        this.id = id;                       
        this.name = name;                   
    }                                       
                                            
    public int getId() {                    
        return id;                          
    }                                       
                                            
    public String getName() {               
        return name;                        
    }                                       
}                                           
`