** NAME ASMA SOHAIL**
**ROLL NO 06**







# Abstract code


package shape;
abstract class shape {
 abstract void display();
}
class A extends shape{
  @Override

   void display(){

          System.out.println("You are using A class");

   }
}
class B extends shape
{
   @Override

   void display()

   {

          System.out.println("You are using B class");

   }
}
class abstractclass{
public static void main(String args[]) {

      A obj = new Circle();

           obj.display();

      B obj1 = new Rectangle();

            obj1.display();

        }
}


# interface code
package intrface;
interface I1 {
 void f1();
}
interface I2{
void f2();
}
class A implements I1,I2{
@Override

public void f1() {

    System.out.println("welcome java");


}


@Override

public void f2() {

    System.out.println("using interface");

     }

public void f3(){

    System.out.println("OOP");

}
}
class example{

public static void main(String[] args) {

    A  obj;

    obj = new A();

    obj.f1();

    obj.f2();

    }


}


