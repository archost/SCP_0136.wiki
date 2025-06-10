## Интерфейс

Что будет в интерфейсе игрока? 

У нас должен быть crosshair, плюсик в центре, чтобы можно было наводиться на объекты и взаимодействовать с ними. Это будет в канвасе. По сути, у него не должно быть никакой логики, просто визуал, так как направление взгляда мы будем определять в скриптах, там, где это нужно. В идеале - с помощью `raycast`.

Всплывающий текст типа - `press E to <interact with SOMETHING>`. Ну вот кстати информацию о предмете мы будем брать с помощью `raycast`. Нужен ли отдельный скрипт, который будет это делать? Ну да. 
Получается он должен отправлять информацию в канвас, если мы навелись на предмет, с которым можно взаимодействовать. И этот объект канваса примет значение названия предмета и постепенно становится непрозрачным. После отведения взгляда он постепенно становится прозрачным. Вроде бы ок.

## Взаимодействие

Нужен интерфейс `interactable`. Получается, нам в идеале нужно сделать и `PlayerController` (или `Interactor` скорее), который будет вызывать метод `Interact()`, если предмет реализует этот интерфейс. Тут есть связь с классом с `raycast`. Подумаю позже, куда и как это засунуть. 

Например, книга (или тип книги - заметка, блокнот) будет "браться в руки" игрока, то есть появляться по центру экрана и, если нужно, добавлять возможность "перелистывать" страницы. Перелистывать страницы можно будет с помощью стрелок? Тогда нужно убрать стрелки из `Move` событий `InputSystem`, чтобы игрок одновременно с перелистыванием не ходил вбок. 
Куда будет деваться сам объект книги? Или вообще любой объект, который мы берем в руки? Для него у объекта `Player` будет отдельный дочерний объект `holdPoint`, который в себе (дочерним) будет содержать текущий активный предмет. Взаимодействовать и/или держать в руках и/или использовать мы можем только один предмет в один момент времени. 

С какими вообще объектами мы можем взаимодействовать? Со статическими - кнопки, двери (при нажатии `E` кнопка нажимается и выполняет свою стороннюю логику, дверь открывается). Тут примерно понятно, что будет в `Interact()`. А что с предметами, которые при взаимодействии с ними будут подниматься, а затем уже мы будем с ними "взаимодействовать"? 

Эти предметы будут наследоваться от абстрактного класса `Item`. Для них нам нужно при взаимодействии поместить их в `holdPoint`, а затем уже взаимодействовать. По сути при подборе у этих предметов будет включаться `action`, а при их сбросе - отключаться. Правильно ли это? Не уверен. 
Что тогда будет у них в `Interact()`? Может быть абстрактный класс `Item` сам будет реализовывать `IInteractable`?

## Переосмысливаем и собираем все в кучу

Итак, все объекты, с которыми мы будем взаимодействовать, будут реализовывать интерфейс `IInteractable`, в котором будет единственный (пока что) метод `Interact(PlayerInteractor interactor)`. В него нужно передавать ссылку на игрока (на его интерактор), зачем - поймем чуть позже.

Для подбираемых предметов сделаем абстрактный класс `Item`, который будет реализовывать интерфейс `IIinteractable`, а также иметь базовую логику `Interact()` для предметов, которая будет вызывать какой-нибудь абстрактный метод типа `Use()`, который мы будем переопределять уже в самих классах предметов по своему. 
Также будет метод `PickUp(PlayerInteractor interactor)`. Вот сюда уже нужна ссылка на игрока. Этот метод будет перемещать предмет в `holdPoint` и включать actions. Ну и еще нужно будет сделать `Drop()`, который будет делать противоположное пикапу. 

Обрабатывать взаимодействия будет `PlayerInteractor`. Он будет постоянно вызывать метод с `raycast`, чтобы проверить, не наводимся ли мы в данный момент на что-то, с чем можно взаимодействовать. Постоянно проверять придется, потому что мы хотим сделать всплывающий текст "нажмите Е чтобы чето там". Если нашли, то вызываем метод типа `ShowPrompt()` у скрипта на тексте, если объект пропал из поля зрения, вызываем `HidePrompt()`, так можно будет сделать плавное высвечивание. 

Сам скрипт на канвасе, который взаимодействует с текстом, будет содержать соответственно ссылку на текст, вышеописанные методы плюс корутины для fade in и fade out. 

Кстати, чтобы не заниматься хуйней и не прописывать в `PlayerInteractor` все типы предметов и соответствующие для них названия, дабы высвечивать нужный текст, дополним интерфейс `IInteractable` методом типа `GetPromptText()` и реализуем его внутри каждого из классов объектов. 

## Пытаемся кодить

Так, я начал писать код и вот что понял. Получается, если мы поднимаем объект, то он уже `IsPickedUp = true`, а дальше мы уже не нажимаем `E`, правильно? Для книги мы перелистываем страницы с помощью стрелок, а для огнестрела мы стреляем, нажимая ЛКМ. То есть `Use()` нам в принципе то и не нужен. Или нужен? А, лучше его оставить. Пусть у нас пока на `Use()` для этих объектов будет какое-то предопределенное действие, типа перевернуть страницу вправо или стрелять. 

- Тогда получается, если текущий объект (в руках) `= null`, то мы выпускаем луч и ищем объекты, с которыми можно взаимодействовать. При нажатии, вызываем у предмета `Interact()`
- Иначе, мы держим в руках предмет. Тут уже мы либо нажимаем `E` и вызываем `Use()` предмета, либо `Q` и сбрасываем предмет.

## Примерная UML-диаграмма

![Pasted image 20250607131341](https://github.com/user-attachments/assets/baf33ff5-6128-44e9-9398-f9d1840565e6)

## Все еще непонятно

Все еще непонятно, как именно будет работать взаимодействие с `InputSystem`. По-моему я и в движении игрока это неправильно сделал, передавал ссылки на отдельные `actions`, хотя на объекте `Player` вместе с компонентом `CharacterController` есть и `Player Input`, в котором есть `Actions` и отдельно `UI Input Module`.  Чето я запутался тут. Ладно, с этим разберемся потом. 

## Еще больше проблем

Итак, я попытался закодить текущую версию и возникла следующая проблема: у нас два типа объектов, с которыми мы можем взаимодействовать, простые объекты с `IInteractable` и предметы с `Item`. Если мы, выпуская `raycast`, вытаскиваем только `IInteractable` у объекта, то мы не можем напрямую взаимодействовать с методами `Item`, если мы подобрали предмет. Все, что мы можем делать - это вызывать `Interact()`. Однако, нам нужно как-то обновлять состояние `isHolding` у игрока, потому что это критически важно. А делать это при таком подходе мы можем только внутри `Item`, значит поле `isHolding` должно быть публичным, что есть нарушение инкапсуляции, да и это в принципе не логично, почему предмет должен говорить, держит игрок что-то или нет? Не должен. 

Тогда нам нужно вытаскивать еще и `Item`, если он есть. И тут идет куча говнокода. Все работает, но выглядит отвратительно:
(ладно, в процессе комментирования кода понял, что currentItem - абсолютно бесполезное поле, уже лучше)

```C#
using System.Runtime.CompilerServices;
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerInteractor : MonoBehaviour 
{
    public Transform holdPoint;

    [SerializeField] private UIPrompt prompt;
    [SerializeField] private Camera playerCamera;

    private Item lastSeenItem; // предмет, на который мы сейчас смотрим
    private IInteractable lastSeenInteractable; // IInteractable, на который мы сейчас смотрим
    
    private float interactionDistance = 5f;

    [SerializeField] private InputActionReference interactionAction;
    [SerializeField] private InputActionReference dropAction;

    private bool isHolding = false; // private, все в порядке

    private void Awake()
    {
        interactionAction.action.Enable();
        dropAction.action.Enable();
    }

    void Update()
    {
        if (!isHolding) // если мы ничего в руках не держим, то вызываем метод CheckInteractable()
        {
            CheckInteractable();
            if (interactionAction.action.triggered && lastSeenInteractable != null) // если нажали на E и мы смотрим на IInteractable
            {
                lastSeenInteractable.Interact(this); // вызываем Interact()
                if (lastSeenItem != null) // если это еще и Item
                {
                    isHolding = true; // то мы его держим в руках
                    prompt.HidePrompt(); // убираем подсказку
                }
            }
        }
        else if (dropAction.action.triggered) // если нажали Q (мы щас держим Item)
        {
            lastSeenInteractable.Interact(this); // вызываем Interact() еще раз, там в коде у Item он вызовет Drop(), потому что isPickedUp = true
            // тоже немного странная логика, но вроде бы норм 
            lastSeenInteractable = null; // сбрасываем IIneractable и Item
            lastSeenItem = null;
            isHolding = false; // больше ниче не держим
        }
    }

    private void CheckInteractable()
    {
        RaycastHit hit;
        bool hasHit = Physics.Raycast(playerCamera.transform.position, playerCamera.transform.forward, out hit, interactionDistance);
        if (hasHit && hit.collider.TryGetComponent<IInteractable>(out var interactable)) // вытаскиваем IInteractable
        {
            if (lastSeenInteractable != interactable)
            {
                lastSeenInteractable = interactable; // кладем объект, на который мы смотрим, в lastSeenInteractable
                prompt.ShowPrompt(interactable.GetPromptText());

                hit.collider.TryGetComponent<Item>(out var item); // вытаскиваем Item
                if (item != null)
                    lastSeenItem = item; // кладем в предмет, на который мы смотрим
            }
        }
        else if (lastSeenInteractable != null) // если мы перестали смотреть на IInteractable
        {
            lastSeenInteractable = null; // обнуляем то
            lastSeenItem = null; // обнуляем это
            prompt.HidePrompt();
        }
    }
}
```

Да вроде уже не так плохо. Но все равно, может быть можно как-то избавиться от хранения обоих `lastSeenItem` и `lastSeenInteractable`?

Пока что пофиг короче. 

Интерфейс `IInteractable`:

```C#
public interface IInteractable
{
    public void Interact(PlayerInteractor interactor);
    public string GetPromptText();
}
```

Абстрактный класс `Item`:

```C#
using UnityEngine;

public abstract class Item : MonoBehaviour, IInteractable
{
    protected bool IsPickedUp { get; private set; }

    public virtual void Interact(PlayerInteractor interactor)
    {
        if (!IsPickedUp) // вот тут если предмет еще не поднят, то мы вызываем PickUp() при нажатии E
        {
            PickUp(interactor);
        }
        else // а если уже поднят, нажатие на Q в PlayerInteractor снова вызовет Interact() у этого предмета
        // а тут isPickedUp = true, значит вызовется эта ветка с Drop()
        {
            Drop();
        }
    }

    public virtual void PickUp(PlayerInteractor interactor)
    {
        IsPickedUp = true;

        transform.SetParent(interactor.holdPoint);
        transform.localPosition = Vector3.zero;
        transform.localRotation = Quaternion.identity;

        if (TryGetComponent<Rigidbody>(out var rigidbody))
        {
            rigidbody.isKinematic = true;
        }

        EnableActions();
    }

    public virtual void Drop() 
    {
        if (!IsPickedUp) return;

        IsPickedUp = false;

        transform.SetParent(null);

        if (TryGetComponent<Rigidbody>(out var rigidbody))
        {
            rigidbody.isKinematic = false;
        }

        DisableActions();
    }

    public virtual string GetPromptText()
    {
        return "Item interaction";
    }

    protected abstract void Use();
    protected abstract void EnableActions();
    protected abstract void DisableActions();
}

```

Примерные реализации:

Дверь (анимацию открытия сделал с помощью LeanTween, его надо отдельно в юнити импортировать):
```C#
using System.Collections;
using UnityEngine;

public class Door : MonoBehaviour, IInteractable
{
    [SerializeField] private GameObject doorHinge; // так не надо, надо pivot у двери настроить, я просто не помню как
    private bool isOpen = false;

    public void Interact(PlayerInteractor interactor)
    {
        if (!isOpen)
        {
            LeanTween.rotateY(doorHinge, -75, 1f).setEase(LeanTweenType.easeOutQuad);
            isOpen = true;
        }
        else
        {
            LeanTween.rotateY(doorHinge, 0, 1f).setEase(LeanTweenType.easeOutQuad);
            isOpen = false;
        }
    }

    public string GetPromptText()
    {
        if (!isOpen) 
        {
            return "Нажмите E, чтобы открыть дверь";
        }
        return "Нажмите E, чтобы закрыть дверь";
    }
}
```

Книга (не обращайте особого внимания на логику перелистывания, я не знал как по нормальному сделать так, чтобы была задержка между нажатиями, скорее всего надо что-то в `InputActons` сделать, но я поигрался там с `Interactions` и ниче не вышло):
```C#
using UnityEngine;
using UnityEngine.InputSystem;

public class Book : Item
{
    [SerializeField] private int totalPages = 10;
    private int currentPage = 0;

    public InputActionReference flipPageAction;

    private float nextFlipTime;
    private float flipDelay = 0.5f;

    protected override void Use()
    {
        currentPage++;
        Debug.Log($"Перевернули на страницу {currentPage}");
    }

    protected override void EnableActions()
    {
        flipPageAction.action.Enable();
    }

    protected override void DisableActions()
    {
        flipPageAction.action.Disable();
    }

    private void Update()
    {
        if (IsPickedUp)
        {
            float flipDirection = flipPageAction.action.ReadValue<float>();

            if (Time.time >= nextFlipTime && Mathf.Abs(flipDirection) > 0.5f)
            {
                TurnPage((int)Mathf.Sign(flipDirection));
                nextFlipTime = Time.time + flipDelay;
            }
        }
    }

    private void TurnPage(int direction)
    {
        int newPage = Mathf.Clamp(currentPage + direction, 0, totalPages - 1);

        if (newPage != currentPage)
        {
            currentPage = newPage;
            Debug.Log($"Page: {currentPage}");
        }
    }

    public override string GetPromptText()
    {
        return "Нажмите Е, чтобы взять книгу";
    }
}
```

Пока как-то так, вроде работает.