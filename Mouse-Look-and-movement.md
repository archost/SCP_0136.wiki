# Создание FP player controller, движения и направления взгляда относительно камеры

#### Создание объекта

Создадим пустой объект `player`, накинем на него компонент `character controller`. Дочерним сделаем объект цилиндр (пока что), а также камеру. Камеру поставим примерно где голова. Получиться должно примерно так:

![Pasted image 20250604124026](https://github.com/user-attachments/assets/b25ac57c-9b64-4a0b-a578-05bf16842132)

#### Вращение камеры относительно позиции мыши

Для этого создадим отдельный скрипт `MouseLook` и повесим его на объект камеры. 

Движение по оси X будет двигать игрока целиком, а по оси Y - только камеру вверх вниз. Закрепим курсор в центре экрана, чтобы его не было видно и он не скакал по экрану все время. Также добавим сглаживание, чтобы повороты были не слишком резкими. 

```C#
using UnityEngine;
using UnityEngine.InputSystem;

public class SmoothMouseLook : MonoBehaviour
{
    public float mouseSensitivity = 100f;
    public Transform playerBody;
    public float smoothing = 0.1f;

    private float xRotation = 0f;
    private Vector2 smoothedDelta = Vector2.zero;

    void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
    }

    void Update()
    {
        Vector2 mouseDelta = Mouse.current.delta.ReadValue(); // считываем значения мыши

        smoothedDelta = Vector2.Lerp(smoothedDelta, mouseDelta, smoothing);
        // Lerp(начальный вектор, конечный вектор, параметр интерполяции)
        // возвращает промежуточное значение result = a + (b - a) * t
        // для плавного перехода

        float mouseX = smoothedDelta.x * mouseSensitivity;
        float mouseY = smoothedDelta.y * mouseSensitivity;

        xRotation -= mouseY; // если сделать += вращение будет инвертировано
        xRotation = Mathf.Clamp(xRotation, -75f, 75f); // ограничиваем вращение по оси Y на 75 градусов вверх и вниз
        
        transform.localRotation = Quaternion.Euler(xRotation, 0f, 0f); // применяем вращение по Y для камеры

        playerBody.Rotate(Vector3.up * mouseX); // применяем вращение по X для игрока
    }
}
```

Еще у меня был странный баг, когда я прописывал сюда умножение на `Time.deltaTime` экран случайным образом дергался, после того, как я от него избавился, баг пропал. Я так до конца и не разобрался, почему так происходит, но, погуглив, нашел, что такая проблема существует. Надеюсь, это ничего не испортит. 

#### Движение

Для движения создадим отдельный скрипт `PlayerMovement`, в него также добавим сглаживание. 

Здесь используется новая система ввода Unity, пресет `InputSystem_actions` я использовал стандартный, там и так все прописано за нас. 

Самое интересное здесь это сделать так, чтобы движение было соответственно повороту взгляда, то есть позиции мыши. 

```C#
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    public float moveSpeed = 5f;
    public float movementSmoothing = 0.1f;
    public InputActionReference moveAction; // тут в инспекторе выбираю Move из InputSystem_actions
    public Transform cameraTransform;

    private CharacterController controller;
    private Vector3 currentVelocity;
    private Vector3 targetDirection;

    void Awake()
    {
        controller = GetComponent<CharacterController>();
    }

    void Update()
    {
        Vector2 input = moveAction.action.ReadValue<Vector2>(); // считываем значения с клавиатуры
        CalculateTargetDirection(input); // высчитываем targetDirection относительно камеры
        SmoothMovement();
        controller.Move(currentVelocity * Time.deltaTime); // применяем движение к character controller
    }

    void CalculateTargetDirection(Vector2 input)
    {
        if (input.magnitude < 0.1f) // если нет ввода. magnitude возвращает длину вектора
        // magnitude = Mathf.Sqrt(x * x + y * y); 
        {
            targetDirection = Vector3.zero; // сбрасываем направление
            return;
        }

        Vector3 cameraForward = cameraTransform.forward; // - возвращает единичный вектор (длина = 1), указывающий, куда смотрит камера.
	    // Например, если камера смотрит вдоль оси Z, то forward = (0, 0, 1)
        cameraForward.y = 0f; // обнуляем вертикальную составляющую
        cameraForward.Normalize(); // нормализуя, делаем вектор единичным, сохраняя направление

        Vector3 cameraRight = cameraTransform.right;

        targetDirection = (cameraForward * input.y + cameraRight * input.x).normalized * moveSpeed;
    }

    void SmoothMovement()
    {
	    // плавное ускорение до целевой скорости
        currentVelocity = Vector3.Lerp(currentVelocity, targetDirection, movementSmoothing * Time.deltaTime * 10f);
	    // плавное замедление при остановке
        if (targetDirection == Vector3.zero)
        {
            currentVelocity = Vector3.Lerp(currentVelocity, Vector3.zero, movementSmoothing * Time.deltaTime * 5f);
            // *5f - замедление быстрее, чем ускорение
        }
    }
}
```

