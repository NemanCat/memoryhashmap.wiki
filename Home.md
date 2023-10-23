Пакет memoryhashmap реализует функционал простого thread-safe map в памяти с возможностью сохранения данных на диске. Функционал пакета может использоваться для хэширования в памяти сравнительно небольших массивов данных с быстрым доступом к ним по ключу (список сессий пользователя, список микросервисов в информационной системе и т.п.)


Пакет определяет три типа:

- BaseObjectInterface - базовый интерфейс элемента map, который должны реализовывать все типы объекты которых будут хранится в map
- MemoryHashMap - map в памяти без сохранения данных на диск
- PersistentMemoryHashMap - map в памяти с сохранением данных на диск

Интерфейс **BaseObjectInterface** содержит сигнатуру единственного метода

    UnmarshalBaseObjectJSON([]byte) string

выполняющего декодирование объекта из JSON.

Тип **MemoryHashMap** реализует функционал map в памяти без сохранения данных на диск. Ключи map имеют тип string. Для сохранения в map экземпляров объектов объекты должны реализовывать интерфейс BaseObjectInterface.

Пример использования MemoryHashMap:

    import (
     "fmt"

     "github.com/NemanCat/memoryhashmap"
    )

    // тип экземпляры которого будут храниться в map
    type User struct {
     Lastname string
     Firstname string
    }

    // тип должен реализовывать интерфейс BaseObjectInterface
    // единственный метод интерфейса BaseObjectInterface - декодирование объекта из JSON
    func (user *User) UnmarshalBaseObjectJSON(encoded []byte) string {
	  err := json.Unmarshal(encoded, user)
	  if err != nil {
		return err.Error()
	  }
	  return ""
    }

    user1 := User{Lastname: "Иванов", Firstname: "Иван"}
    user2 := User{Lastname: "Петров", Firstname: "Пётр"}
    user3 := User{Lastname: "Марьина", Firstname: "Мария"}
    .....
    // создание нового экземпляра MemoryHashMap
    usermap := CreateMemoryHashMap()
    // добавление в map нового элемента с ключом "1"
    usermap.AddUpdateObject("1",&user1)
    // добавление в map нового элемента с ключом "2"
    usermap.AddUpdateObject("2",&user2)
    // получение списка всех элементов map
    userlist := usermap.GetList()
    for key, value := range userlist {
	fmt.Println(key, value.(*User).Lastname, value.(*User).Firstname)
    }
    // редактирование элемента с ключом "2"
    usermap.AddUpdateObject("2",&user3)
    // поиск элемента с ключом "1"
    found_user := usermap.FindByKey("1")
    fmt.Println(found_user.(*User).Lastname, found_user.(*User).Firstname)
    // удаление элемента с ключом "1"
    usermap.DeleteObject("1")

***

Тип **PersistentMemoryHashMap** реализует функционал map в памяти с сохранением данных на диск в key - value БД [Bolt](https://github.com/etcd-io/bbolt). При создании объекта типа PersistentMemoryHashMap осуществляется попытка загрузки в map данных из БД. В случае невозможности по какой-либо причине подключиться к БД данные хранятся только в памяти. Ключи map имеют тип string. Для сохранения в map экземпляров объектов объекты должны реализовывать интерфейс BaseObjectInterface

Пример использования PersistentMemoryHashMap:

    import (
     "encoding/json"
     "fmt"
     "reflect"

     "github.com/NemanCat/memoryhashmap"
    )

    // тип экземпляры которого будут храниться в map
    type User struct {
     Lastname string
     Firstname string
    }
    // тип должен реализовывать интерфейс BaseObjectInterface
    // единственный метод интерфейса BaseObjectInterface - декодирование объекта из JSON
    func (user *User) UnmarshalBaseObjectJSON(encoded []byte) string {
	  err := json.Unmarshal(encoded, user)
	  if err != nil {
		return err.Error()
	  }
	  return ""
    }

    user1 := User{Lastname: "Иванов", Firstname: "Иван"}
    user2 := User{Lastname: "Петров", Firstname: "Пётр"}
    user3 := User{Lastname: "Марьина", Firstname: "Мария"}
    .....

    // директория в которой находится файл БД
    dbfolder := "/home/myprofile/db"
    // имя файла БД
    dbfile := "users.db"
    // создание нового экземпляра PersistentMemoryHashMap
    pusermap,err := CreatePersistentMemoryHashMap(reflect.TypeOf(User{}),dbfolder,dbfile)
    if err != nil {
        fmt.Println("Не удалось подключиться к БД Bolt, данные будут находиться в памяти без сохранения на диск")
    }
    // добавление в map нового элемента с ключом "1"
    pusermap.AddUpdateObject("1",&user1)
    // добавление в map нового элемента с ключом "2"
    pusermap.AddUpdateObject("2",&user2)
    // получение списка всех элементов map
    userlist := usermap.GetList()
    for key, value := range userlist {
	   fmt.Println(key, value.(*User).Lastname, value.(*User).Firstname)
    }
    // редактирование элемента с ключом "2"
    pusermap.AddUpdateObject("2",&user3)
    // поиск элемента с ключом "1"
    found_user := usermap.FindByKey("1")
    fmt.Println(found_user.(*User).Lastname, found_user.(*User).Firstname)
    // удаление элемента с ключом "1"
    pusermap.DeleteObject("1")


