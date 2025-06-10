# Физика и прыжки персонажа

 Для того, чтобы симулировать гравитацию, нам нужно просто двигать персонажа вниз на некоторое значение каждый кадр. Однако, гравитация применяется во времени, то есть скорость будет увеличиваться во время полета. 
 
![Pasted image 20250604131716](https://github.com/user-attachments/assets/d2da1ac0-b966-4e8a-9e3f-e78c848cdfc1)

Поэтому нам нужно создать отдельную переменную `velocity`, в которой будет хранится и изменяться скорость. 

```C#
public float gravity = -9.81f;

private Vector3 velocity;

...

	velocity.y += gravity * Time.deltaTime;
	controller.Move(velocity * Time.deltaTime);

...
```

Теперь игрок будет падать, однако мы постоянно увеличиваем значение `velocity`, нам нужно его сбрасывать каждый раз, когда мы касаемся земли. 

Для этого создадим пустой объект `GroundCheck` и поместим его в нижнюю часть персонажа. Он будет проверять столкновение с другими объектами с помощью метода `CheckSphere()`, который будет проецировать сферу и проверять, с чем она соприкасается. 

```C#
public float gravity = -9.81f;
private Vector3 velocity;

public Transform groundCheck;
public float groundDistance = 0.4f;
public LayerMask groundMask;

private bool isGrounded;

...

	isGrounded = Physics.CheckSphere(groundCheck.position, groundDistance, groundMask);

	if (isGrounded && velocity.y < 0)
	{
		velocity.y = 0; 
	}

	velocity.y += gravity * Time.deltaTime;
	controller.Move(velocity * Time.deltaTime); // умножаем на Time.deltaTime второй раз, по формуле

...
```

Для того, чтобы все работало, нужно создать отдельную маску  `Ground`, пометить ею пол и любые объекты, которые являются поверхностями и указать эту маску в инспекторе для компонента, на котором висит этот код. 

#### Прыжок

Для прыжка будем использовать следующую формулу:

![Pasted image 20250604140547](https://github.com/user-attachments/assets/715885a5-ee46-448a-9fa5-32abfa98c896)

Все, что нам нужно сделать - это проверить, находится ли игрок на поверхности и нажимает ли он кнопку прыжка. И если это так, то мы можем просто изменить значение `velocity.y`, в зависимости от того, насколько высоко мы хотим прыгнуть. 

Готовый скрипт `PlayerPhysics`:

```C#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerPhysics : MonoBehaviour
{
    private float gravity = -19.62f;
    private float jumpHeight = 3f; // определяем высоту прыжка
    private float groundDistance = 0.4f;

    private bool isGrounded;
    private Vector3 velocity;
    private CharacterController controller;

    public InputActionReference jumpAction; // ссылка на действие для прыжка
    public Transform groundCheck;
    public LayerMask groundMask;

    void Awake()
    {
        controller = GetComponent<CharacterController>();
        jumpAction.action.Enable();
    }

    void Update()
    {
        isGrounded = Physics.CheckSphere(groundCheck.position, groundDistance, groundMask);

        if (isGrounded && velocity.y < 0)
        {
            velocity.y = -2f;
        }

        if (jumpAction.action.triggered && isGrounded)
        // если игрок на земле и нажимает кнопку прыжка
        {
            velocity.y = Mathf.Sqrt(jumpHeight * -2f * gravity);
            // меняем velocity.y на значение по формуле
        }

        velocity.y += gravity * Time.deltaTime;
        controller.Move(velocity * Time.deltaTime);
    }
}
```