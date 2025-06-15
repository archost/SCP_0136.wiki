Лифт довольно понятная вещь но всё-таки распишу что он будет делать.
Итак игрок нажимает на кнопку призыва лифта. Лифт приходит на текущий этаж и открывает лифт. В лифЛифтте будет панелька с кнопками этажа. Игрок выбирает нужные ему этаж. Дверь лифта закрывается и лифт едет на указанный этаж. После выхода из лифта дверь лифта закрывается.
Вроде бы просто но я помучился с ним.


## Код Лифта
Точки куда нужно ехать находятся в списке points. А в кнопке находиться номер точки куда нужно поехать лифту.
```Cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Lift : MonoBehaviour
{
    public Animator animator; 
    public List<Transform> points;
    public int currentPoint = 0;
    public float speed = 5f;
    public float startTime = 1f; //время после нажатия на кнопку после которого лифт поедет
    public float doorCloseTime = 4f;

    private LiftState liftState;
    private PlayerMovement playerMovement;
    private PlayerPhysics playerPhysics;

    private void Start()
    {
        liftState = new LiftAfkState();
    }

    private void Update()
    {
        liftState.StateExecute();
    }

    public void LiftAfkStateApplication() //лифт остонавливаеться и двери лифта открывються
    {
        liftState = new LiftAfkState();
        OpenDoor();
        StartCoroutine(CloseDoorAfterDelay(doorCloseTime)); //через время двери закроются
    }

    public void LiftMoweStateApplication()
    {
        liftState = new LiftMoweState(this, transform, points[currentPoint].transform, speed);
        OnOrOffPlayerSkripts(false);
    }

    public void OnOrOffPlayerSkripts(bool onOrOff) //классы playerMovement и playerPhysics отключаются так как из за них при движении лифта камера дёргаеться
    {
        if (playerMovement != null)
        {
            playerMovement.enabled = onOrOff;
            playerPhysics.enabled = onOrOff;
        }
    }

    public void OpenDoor()
    {
        animator.SetBool("isOpen", true);
    }

    public void CloseDoor()
    {
        animator.SetBool("isOpen", false);
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            other.transform.SetParent(transform);
            playerMovement = other.GetComponent<PlayerMovement>();
            playerPhysics = other.GetComponent<PlayerPhysics>();
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Player"))
        {
            other.transform.SetParent(null);
            playerMovement = null;
            playerPhysics = null;
        }
    }

    public IEnumerator StartMove()
    {
        yield return new WaitForSeconds(startTime);
        LiftMoweStateApplication();
    }

    public IEnumerator CloseDoorAfterDelay(float time)
    {
        yield return new WaitForSeconds(time);
        CloseDoor();
    }
}

```

Вроде бы тут все понятно. Просто передает на какой этаж ехать и запускает сам лифт.
```Cs
using UnityEngine;

public class LiftButton : MonoBehaviour , IInteractable
{
    public int floorNuber; //на какой этаж двигать. Щитаеться с нуля
    [SerializeField] private Lift lift;

    public virtual string GetPromptText()
    {
        return "этаж номер " + floorNuber;
    }

    public virtual void Interact(PlayerInteractor interactor)
    {
        lift.currentPoint = floorNuber; //указываем лифту на какой этаж двигать
        lift.CloseDoor();
        StartCoroutine(lift.StartMove());
    }
}
```

Решил сделать систему состояний из двух состояний. Первый это состояние движения на нужный этаж. А второе это состояние бездействия лифта. 
Это работает так: Изначально лифт в состоянии афк но после нажатия кнопки лифт переходит в состояние движения на нужный этаж. Когда лифт доезжает туда то он возвращается в состояние афк.

```Cs
using UnityEngine;

public abstract class LiftState 
{
    public abstract void StateExecute();
}
```

```Cs
public class LiftAfkState : LiftState
{
    public override void StateExecute()
    {
        
    }
}
```

```Cs
using UnityEngine;

public class LiftMoweState : LiftState
{
    protected Transform liftTransform;
    protected Transform pointTransform;
    protected Lift lift;
    protected float speed;

    public LiftMoweState(Lift lift, Transform liftTransform, Transform pointTransform, float speed)
    {
        this.lift = lift;
        this.liftTransform = liftTransform;
        this.pointTransform = pointTransform;
        this.speed = speed;
    }

    public override void StateExecute()
    {
        liftTransform.position = Vector3.MoveTowards(liftTransform.position, pointTransform.position, speed * Time.deltaTime);

        if (Vector3.Distance(liftTransform.position, pointTransform.position) < 0.01f)
        {
            lift.LiftAfkStateApplication();
            lift.OnOrOffPlayerSkripts(true);
        }
    }
}
```

## Разъяснения
Наверное после ознакомлении с кодом вы заметили что во время входа в лифт игрок становиться частью лифта а также playerMovement и playerPhysics отключаются при езде в лифте. Это делается из-за того что если этого не делать то камера неприятно дергается.  
Но это также означает что при езде на лифте игрок не сможет двигаться.

![Сним123123ок](https://github.com/user-attachments/assets/e724efef-aa2b-4ecd-94cf-95ae2da0ddc2)

Также расписал схему лифта в идро.
Может пригодиться.

[Динар - iDroo](https://app.idroo.com/ru/boards/YBdpdXvfoW)