Итак, нам нужно уметь проигрывать следующие "типы" звуков:
- Фоновая музыка - background music
- Ваншоты (открывание двери, нажатие на кнопку, выстрел и так далее) - oneshots
- Звуковые эффекты с заданной продолжительностью (звук шагов, лифт) - ambience (нет, но пусть так называется)

Фоновая музыка для разных локаций разная. Для первого этажа - одна, для шестого - другая, для бекрумс - третья, причем, когда мы заходим, например, в лифт, музыка должна прекратиться. То есть должны быть зоны-триггеры для фоновой музыки?

Ваншоты должны проигрываться из предмета, с которым произошло взаимодействие, все-таки 3д сцена. 

Звуковые эффекты ходьбы и поднятия на лифте должны проигрываться все время, пока идет действие. Тут два подхода: 
- Одна длинная звуковая дорожка, которая начинает проигрываться в начале действия и останавливается в конце действия
- Короткая звуковая дорожка, которая будет повторяться во время действия

Ну еще звуки UI есть, да. У нас особо UI не будет, так что можем и не добавлять. А можем и добавить.

## Думайте

Пока есть идея сделать класс `AudioManager` синглтоном, чтобы можно было вызывать какой-нибудь `PlaySound()` из любого скрипта. Например, при открытии двери мы просто пишем `AudioManager.instance.PlaySound(...)` и все. 

Для фоновой музыки можно сделать триггерные зоны и вызывать `PlaySound()` с соответствующими аргументами в `OnTriggerEnter()`.

Для эмбиента пока не знаю. 

Нам нужно выделить типы звуков, сделаем `enum`:

```C#
public enum AudioType
{
    Music,      // Фоновая музыка
    OneShot,    // Ваншоты 
    Ambient,    // Эмбиент
    UI          // Интерфейс
}
```

Давайте сначала разберемся, каким образом звуки будут проигрываться непосредственно от объекта в случае ваншотов. Хотя нет. Сначала надо понять, вообще где и как будут создаваться `AudioSource`, как задавать им определенные звуки и так далее.

Вообще сама идея `AudioManager` в том, чтобы он сам создавал `AudioSource`, применял нужный аудиофайл и воспроизводил определенным образом, в зависимости от типа аудио. Иначе нам бы пришлось вручную на сцене накидывать на каждый объект `AudioSource` и задавать звук. В принципе и так можно сделать, но это скучно. Хотя наверное задавать звуки все же придется...

Я тут подумал, может быть лифт лучше сделать просто отдельной триггерной зоной. И в лифте будет играть elevator music, на контрасте таком с окружением и остальной фоновой музыкой. А для шагов по-любому отдельный скрипт нужен. То есть нужен ли нам вообще тип `ambient`? Ладно, это потом. 

## Общая идея и объяснение

Короче, я тут поискал, подумал и в итоге скомпилировал примерную идею того, как это все будет работать. Я правда даже не знаю, как это правильно объяснить, чтобы понятно было...

Ваншоты мы будем задавать для каждого предмета отдельно, то есть, например, на префаб двери придется закинуть нужный аудиоклип. И кнопки. И тому подобное. 

Для фоновой музыки сделаем типа "базу данных":

```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "MusicDatabase", menuName = "Audio/Music Database")]
public class MusicDatabase : ScriptableObject
{
    [System.Serializable]
    public class MusicZoneClip // вспомогательный сериализуемый класс, чтобы можно было задать массив зона-клип в инспекторе
    {
        public MusicZoneType zoneType;
        public AudioClip clip;
    }

    public MusicZoneClip[] musicZones; // массив таких пар, из которого потом будем доставать нужное

    public AudioClip GetClipForZone(MusicZoneType zoneType) // в основном классе будем получать нужный аудиоклип для конкретной зоны
    {
        foreach (var zone in musicZones)
        {
            if (zone.zoneType == zoneType)
                return zone.clip;
        }
        return null;
    }
}
```

Ну и соответственно `enum` для отдельных звуковых зон:

```C#
public enum MusicZoneType
{
    None,           // Без музыки
    FirstFloor,     // Первый этаж
    SixthFloor,     // Шестой этаж
    Backrooms,      // Бэкрумс
    Elevator        // Лифт
}
```

Создадим такой объект и зададим там соответствующие "зона - аудиоклип". 

Понятно, откуда берутся звуки? Теперь разберемся, кто их будет воспроизводить. 

Воспроизводить звук может только объект, на котором есть компонент `AudioSource`. Созданием и управлением такими объектами будет заниматься отдельный класс `AudioSourcePool`. В чем его задача:
- Создавать объекты с `AudioSource`, если на данный момент нет доступных для использования
- Следить за активными на данный момент аудио объектами
- Отправлять те аудио объекты, которые закончили воспроизведение, в пул доступных для использования

То есть главный класс, в момент вызова его метода `PlaySound()` будет обращаться к пулу `AudioSourcePool` и получать от него объект, который может воспроизвести звук. По истечению его срока действия, объект будет возвращаться в пул доступных объектов для воспроизведения. Это скорее для ваншотов. Точнее только для них.

Таким образом, мы освобождаемся от необходимости создавать объекты с `AudioSource` самим и как-то следить за ними. В основном классе мы получаем полный контроль за объектом, воспроизводящим звук, таким образом, мы можем, например, менять его позицию, для объемного звука ваншотов (т.е. делать так, чтобы звук играл "из двери"). 

Для фоновой музыки сделаем отдельные методы в главном классе и корутины, для плавного перехода. Тут с точки зрения архитектуры ничего нового не добавляется. 

Также добавим вспомогательный класс `AudioHandle`, который просто будет оберткой вокруг `AudioSource`. Он должен:
- Хранить ссылку на конкретный `AudioSource`, который воспроизводит звук
- Содержать информацию о категории звука
- Иметь свойство `IsValid`, которое дает возможность проверить, "жив" ли еще звук, то есть не был ли он остановлен или возвращен обратно в пул
- Иметь метод `Invalidate()`, который дает возможность явно пометить звук, как не валидный (например, при остановке). 

Без него нам пришлось бы отдельно передавать `AudioSource` и его категорию, а еще мы бы рисковали работать с возвращенными в пул источниками. Ну и в целом он будет использоваться для предотвращения ошибок, вызванных я уже сказал чем и еще чем-нибудь. 

Немного про основной класс `AudioManager`:
- PlaySound(<ссылка на клип, категория звука, позиция и другое>)
- EnterMusicZone(MusicZoneType zoneType)
- И другие вспомогательные методы, пока не важно

Этот класс будет синглтоном, то есть у нас в игре может существовать только один его экземпляр. Достигаться это будет с помощью этого:

```C#
	private void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
```

Если не совсем понимаете, что такое синглтон, лучше загуглите. По этому `Instance` мы сможем вызывать его публичные методы где угодно. 

В принципе в целом этого достаточно для понимания. Предлагаю перейти к коду, а потом посмотреть на схемы, на которых должно быть видно, куда чего идет и что откуда берется. 

## Кодируемся

Начнем с обертки `AudioHandle`:

```C#
using UnityEngine;

public class AudioHandle
{
    public AudioSource Source { get; private set; }
    public AudioCategory Category { get; }
    public bool IsValid => Source != null; // свойство, отображающее, валидный ли handle

	// статическое свойство, чтобы можно было как-то представить невалидный handle
	// ну, например, вернуть его в ветке с ошибкой, когда нет AudioSource
	public static AudioHandle Invalid => new AudioHandle(null, AudioCategory.OneShot);

    public AudioHandle(AudioSource source, AudioCategory category) // просто конструктор
    {
        Source = source;
        Category = category;
    }

    public void Invalidate() // чтобы сделать handle не валидным вручную
    {
        Source = null;
    }
}
```

Класс `AudioSourcePool`, который управляет создает и управляет пулами воспроизводящих объектов:

```C#
using UnityEngine;
using System.Collections.Generic;

public class AudioSourcePool
{
    private Queue<AudioSource> _available = new Queue<AudioSource>(); // доступные источники будут храниться в очереди
    private List<AudioSource> _active = new List<AudioSource>(); // активные будут храниться в списке
    private GameObject _parent; // Объект, который будет родительским для объекта с источником

	public IEnumerable<AudioSource> ActiveSources => _active; // публичное свойство для доступа к списку активных источников
	// в главном классе увидите, в каком месте это нужно

    public AudioSourcePool(GameObject parent, int initialSize)
    {
        _parent = parent;
        for (int i = 0; i < initialSize; i++)
        {
            CreateNewSource(); // создаем столько источников, сколько мы укажем в главном классе (минимальное изначальное количество)
        }
    }

    public AudioSource Get() // вот этот метод будет выдавать объекты с источниками в главный класс
    {
        if (_available.Count == 0) // если нет свободных на данный момент, нужно создать еще
        {
            CreateNewSource();
        }

        var source = _available.Dequeue(); // вытаскиваем из очереди доступный источник
        _active.Add(source); // добавляем его в активные
        return source;
    }

    public void Return(AudioSource source) // возвращает источник обратно в пул доступных
    {
        source.Stop();
        source.clip = null;
        _active.Remove(source);
        _available.Enqueue(source);
    }

	// вспомогательный метод, с его помощью в главном классе мы сможем получить категорию звука по источнику
	// там понятно будет, зачем
    public bool Contains(AudioSource source) => _available.Contains(source);

    private void CreateNewSource() // создание нового источника
    {
        var go = new GameObject("AudioSource");
        go.transform.SetParent(_parent.transform);
        var source = go.AddComponent<AudioSource>();
        source.playOnAwake = false;
        _available.Enqueue(source); // кладем в очередь
    }
}
```

Главный класс `AudioManager`:

```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AudioManager : MonoBehaviour
{
    public static AudioManager Instance {  get; private set; } // через него получим доступ ко всем публичным методам

    [Header("Настройки громкости")]
    [Range(0, 1)] public float masterVolume = 1f;
    [Range(0, 1)] public float musicVolume = 0.8f;
    [Range(0, 1)] public float sfxVolume = 1f;
    [Range(0, 1)] public float ambientVolume = 0.7f;

    [Header("Настройки пула")] // задаем, сколько изначально будет источников
    [SerializeField] private int initialMusicSources = 2;
    [SerializeField] private int initialOneShotSources = 10;
    [SerializeField] private int initialAmbientSources = 5;

    private MusicZoneType _currentMusicZone = MusicZoneType.None; // текущая аудио зона, в которой мы находимся (первый этаж там, шестой)
    private Dictionary<AudioCategory, AudioSourcePool> _pools; // пулы для каждой категории звука
    private Dictionary<MusicZoneType, AudioHandle> _activeMusic; // словарь с активной на данный момент музыкой

    private Coroutine _musicTransitionCoroutine; // для перехода между музыкальными зонами
    [SerializeField] private float _musicCrossfadeDuration = 2f; // длительность перехода

    [SerializeField] private MusicDatabase _musicDatabase; // сюда накидываем созданный объект MusicDatabase, где мы задали зоны-треки

    private void Awake()
    {
        if (Instance != null && Instance != this) // сетап синглтона
        {
            Destroy(gameObject);
            return;
        } 

        Instance = this;
        DontDestroyOnLoad(gameObject);

        InitializePools(); 
        _activeMusic = new Dictionary<MusicZoneType, AudioHandle>();
    }

    private void InitializePools() // создаем источники (точнее пулы с источниками) для каждого типа звука
    {
        _pools = new Dictionary<AudioCategory, AudioSourcePool>
        {
            {AudioCategory.Music, new AudioSourcePool(gameObject, initialMusicSources) },
            {AudioCategory.Oneshot, new AudioSourcePool(gameObject, initialOneShotSources) },
            {AudioCategory.Ambient, new AudioSourcePool(gameObject, initialAmbientSources) },
            {AudioCategory.UI, new AudioSourcePool(gameObject, 2) }
        };
    }

    public AudioHandle PlaySound( // основной метод проигрывания звуков
        AudioClip clip, // ссылка на сам аудиоклип
        AudioCategory category,
        Vector3 position = default, // тут будем менять для 3д звуков (ваншотов)
        bool loop = false, // для фоновой музыки = true
        float spatialBlend = 0f, // объемность, 0f для музыки, 1f для ваншотов
        float volumeMultipiler = 1f
        )
    {
        if (clip == null)
        {
            Debug.LogWarning("Некорректные параметры");
            return AudioHandle.Invalid; // вот тут кстати возвращаем этого инвалида из AudioHandle
        }

        var source = _pools[category].Get(); // из AudioSourcePool для данной категории получаем свободный источник
        source.transform.position = position;

        source.clip = clip;
        source.loop = loop;
        source.spatialBlend = spatialBlend;

        float volume = volumeMultipiler * masterVolume;

        switch(category)
        {
            case AudioCategory.Music: volume *= musicVolume; break;
            case AudioCategory.Oneshot: volume *= sfxVolume; break;
            case AudioCategory.Ambient: volume *= ambientVolume; break;
        }

        source.volume = volume;

        source.Play(); // воспроизводим звук

        if (!loop) // если это ваншот, его нужно вернуть обратно в пул после воспроизведения
        {
            StartCoroutine(ReturnToPoolAfterPlay(source, category, clip.length));
        }

        return new AudioHandle(source, category); // вот тут тоже возвращаем handle
        // там, где мы вызываем метод PlaySound() мы можем хранить этот handle и чекать его валидность если нужно
    }

    private IEnumerator ReturnToPoolAfterPlay(AudioSource source, AudioCategory category, float duration)
    {
        yield return new WaitForSeconds(duration); // тупо ждем, пока закончится воспроизведение
        _pools[category].Return(source); // возвращаем обратно в пул (см. AudioSourcePool.Return())
    }

    public void StopSound(AudioHandle handle) // остановка звука
    {
        if (!handle.IsValid) return; // если handle не валидный, останавливать нечего, там AudioSource = null

        var source = handle.Source;
        source.Stop();
        _pools[handle.Category].Return(source); // возвращаем обратно в пул
        handle.Invalidate(); // делаем handle инвалидом, потому что все, он уже в пуле и не может сейчас воспроизводить звук
    }

    public void EnterMusicZone(MusicZoneType zoneType) // метод для звуковых зон, для фоновой музыки в них
    {
        if (zoneType == _currentMusicZone) return;

        if (_musicTransitionCoroutine != null) // если на данный момент уже есть корутина перехода, останавливаем ее и потом запускаем новую
        {
            StopCoroutine(_musicTransitionCoroutine);
        }

		// эту
        _musicTransitionCoroutine = StartCoroutine(TransitionMusic(zoneType));
    }

    private IEnumerator TransitionMusic(MusicZoneType newZoneType) // переход между зонами
    {
        AudioClip newClip = _musicDatabase.GetClipForZone(newZoneType); // получаем аудио клип из нашей "базы данных"

        if (newClip == null) yield break;

        if (_activeMusic.TryGetValue(_currentMusicZone, out var oldMusic)) // если сейчас мы находимся в какой-то определенной звуковой зоне
        // и у нас играет фоновая музыка
        {
            float startVolume = oldMusic.Source.volume;
            float elapsed = 0f;

            while (elapsed < _musicCrossfadeDuration) // плавный переход громкости от startVolume до 0f 
            {
                oldMusic.Source.volume = Mathf.Lerp(startVolume, 0f, elapsed/_musicCrossfadeDuration);
                elapsed += Time.deltaTime;
                yield return new WaitForEndOfFrame();
            }
            
            StopSound(oldMusic); // останавливаем ее полностью
            _activeMusic.Remove(_currentMusicZone); // и убираем из активной
        }

		// проигрываем новую музыку, но начинаем с громкости 0f
        var newMusic = PlaySound(newClip, AudioCategory.Music, loop: true, spatialBlend: 0f, volumeMultipiler: 0f);

        float newElapsed = 0f;
        while (newElapsed < _musicCrossfadeDuration) // плавный переход громкости от 0f до masterVolume * musicVolume
        {
            newMusic.Source.volume = Mathf.Lerp(0f, masterVolume * musicVolume, newElapsed / _musicCrossfadeDuration);
            newElapsed += Time.deltaTime;
            yield return new WaitForEndOfFrame();
        }

        _activeMusic[newZoneType] = newMusic; // добавляем в активную музыку
        _currentMusicZone = newZoneType; // обновляем текущую зону, в которой мы находимся
    }

    public void SetMasterVolume(float volume) // дальше особо нечего объяснять, просто регулировка громкости
    {
        masterVolume = Mathf.Clamp01(volume); // Clamp01 ограничивает значение от 0 до 1
        UpdateAllVolumes();
    }

    private void UpdateAllVolumes()
    {
        foreach (var pool in _pools.Values)
        {
            foreach (var source in pool.ActiveSources) // вот тут поднадобилось свойство ActiveSources из AudioSourcePool
            // мы по нему итерируемся, поэтому и IEnumerable
            {
                if (!source.isPlaying) continue;

                float baseVolume = masterVolume;

                switch (GetCategoryForSource(source))
                {
                    case AudioCategory.Music:
                        source.volume = baseVolume * musicVolume;
                        break;
                    case AudioCategory.Oneshot:
                        source.volume = baseVolume * sfxVolume;
                        break;
                    case AudioCategory.Ambient:
                        source.volume = baseVolume * ambientVolume;
                        break;
                }
            }
        }
    }

    private AudioCategory GetCategoryForSource(AudioSource source) // это тоже понятно, че делает
    {
        foreach (var pair in _pools)
        {
            if (pair.Value.Contains(source))
            {
                return pair.Key;
            }
        }
        return AudioCategory.Oneshot;
    }
    
}
```

Ну и последнее, класс `MusicZone` для зон с фоновой музыкой:

```C#
using UnityEngine;

public class MusicZone : MonoBehaviour
{
    [SerializeField] private MusicZoneType _zoneType;

    private void OnTriggerEnter(Collider other) // при входе в зону проигрываем соответствующую фоновую музык
    {
        if (other.CompareTag("Player"))
        {
            AudioManager.Instance.EnterMusicZone(_zoneType);
        }
    }
}
```

## Как выглядела схема

Если запутались, вот примерно где что с кем взаимодействует:

Ваншоты:
![Pasted image 20250611230249](https://github.com/user-attachments/assets/28b4277e-612d-4146-bf54-a55540e26f78)

Зоны:
![Pasted image 20250611230323](https://github.com/user-attachments/assets/4c3c44c6-c6f9-4bff-ad3d-433c2201fa0b)

Надеюсь, хоть что-то видно. 

## Как использовать

Во-первых, нужно закинуть в папку Sounds проекта звуки и музыку. Потом нормальную иерархию для звуков и музыки сделаем, пока не важно. 

Во-вторых, нужно создать объект `MusicDatabase` и задать нужные аудиоклипы для конкретных зон. 

Затем создаем пустой объект для `AudioManager` и кидаем на него соответствующий скрипт. В него закидываем `MusicDatabase`, настраиваем громкость и количество источников по пулам.

### Для ваншотов:

В коде самого объекта, с которым происходит взаимодействие, просто вызываем метод `PlaySound()` с нужными параметрами. Естественно, нужно сделать сериализуемое поле для аудиоклипа. Вот пример с дверью:

```C#
using System.Collections;
using UnityEngine;

public class Door : MonoBehaviour, IInteractable
{
    [SerializeField] private GameObject doorHinge;

    [SerializeField] private AudioClip _doorOpen; // ссылки на звуки открытия и закрытия
    [SerializeField] private AudioClip _doorClose;

    private bool isOpen = false;

    public void Interact(PlayerInteractor interactor)
    {
        if (!isOpen)
        {
	        // вызываем метод PlaySound(), передавая в него звук, категорию, позицию двери и указываем, что это 3д звук (spatialBlend: 1f)
            AudioManager.Instance.PlaySound(_doorOpen, AudioCategory.Oneshot, transform.position, spatialBlend: 1f);
            LeanTween.rotateY(doorHinge, -75, 1f).setEase(LeanTweenType.easeOutQuad);
            isOpen = true;
        }
        else
        {
	        // тут то же самое, но со звуком закрытия
            AudioManager.Instance.PlaySound(_doorClose, AudioCategory.Oneshot, transform.position, spatialBlend: 1f);
            LeanTween.rotateY(doorHinge, 0, 1f).setEase(LeanTweenType.easeOutQuad);
            isOpen = false;
        }
    }
}
```

### Для фоновой музыки:

Создаем пустой объект с коллайдером, помечаем коллайдер как `Is Trigger` (ну либо на готовый объект накидываем коллайдер, без разницы, я пока не знаю, как лучше). Добавляем объекту скрипт `MusicZone`. В `ZoneType` указываем нужную зону. В принципе это все.