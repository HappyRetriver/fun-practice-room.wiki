using System; 상속 이해와 연습을 위해 진행하였습니다. 
namespace choi {
    abstract class Animal 
    {
        public abstract void speak();    -부모 클래스에서 계약 조건을 정의
    }

    class dog : Animal                   -작식 클래스에서 부모(animal)을 상속 진행.
    {
        public override void speak()     -부모의 메서드 계약을 이행함
        {
            Console.WriteLine("강아지");
        }
    }
    class deer : Animal
    {
        public override void speak()
        {
            Console.WriteLine("사슴");
        }
    }
    class cat : Animal
    {
        public override void speak()
        {
            Console.WriteLine("고양이");
        }

    }

    class program
    {
        static void Main()
        {
            Console.WriteLine("1:강아지, 2: 고양이, 3:사슴 ");
            int input = int.Parse(Console.ReadLine());   

            Animal animal = null;   - 이후 switch에서 조건에 따라 서로 다른 자식타입의 객체를 대입 하기위해 null을 사용한다.(컴파일 시점에 값이 대입되었다는 것이 보장되지않는경우에는 에러가 발생하기 때문에 null을 사용하여 초기화가 필요하다.(switch의 조건에서 객체를 선언 하지않는 경우는 default 경우에만 해당하며 return으로 메서드를 종료 시키기  때문에 이경우에는 null없이 변수만 선언하더라도 에러가 일어나지 않는다.

            switch (input)
            {
                case 1:
                    animal = new dog();
                    break;
                case 2:
                    animal = new cat();
                    break;
                case 3:
                    animal = new deer();
                    break;
                default:
                    Console.WriteLine("잘못된 입력입니다.");
                    return;
            }
            animal.speak();
        }
    }
}
