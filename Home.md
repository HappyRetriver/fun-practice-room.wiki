using UnityEngine;

public class working : MonoBehaviour  
 -> 상속 진행
{
    
public float speed = 5f; 
    
-> float타입의 값 5.0를 넣고싶지만 5.0; 로 작성하는경우에는 기본적으로 doble 타입을 가지기 때문에 리터럴 접미사로 사용하여 float -> f로 작성하여 speed변수에 갑을 대입한다. 
    
private Rigidbody2D rb;
    2d물리 컴포넌트 타입으로  속도, 중력 ,힘 등의 영향을 받는 컴포넌트이다.
    
private Vector2 moveInput;
    vector2느 2차원 백터로 실수 x,y축 두개의 이루어진 묶음을 가지고있다.

   
 void Start()
    {
        
rb = GetComponent<Rigidbody2D>();
해당 과정은 제네릭 메서드 호출로 <>안의 Rigidbody2D컴포터넌트를 찾아서 반환하는 메서드이다.
    }
    
void Update() -> 프레임 단위로 호출된다.
    {
        
float x = Input.GetAxisRaw("Horizontal");
        
x값에 좌우값을 대입시키기 위한 상황이다 Input.GetAxisRaw 메서드를 호출해서
       

 매개변수(키값)와 일치하는 aix를 찾아 값을 읽어서 반환한다
       
 
float y = Input.GetAxisRaw("Vertical");
      
상하값
        

moveInput = new Vector2(x, y).normalized;

구조체를 생성하여 Vector2의 값을 대입하는 중이며 해당 값의 방향은 유지하고 벡터의 길이를 1로 고정하는 normalized 속성을 사용했다.
    }
    
void FixedUpdate() -> 시간단위로 호출된다.
    {
      
 rb.velocity = moveInput * speed;
        
해당 속성 velocity에 방향 및 속성을 대입하면 이동을 발생시킨다.
    }
}
