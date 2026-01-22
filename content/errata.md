---
title: Errata
---

# Errata for "Go Programmer Interview and Exam Handbook"

Please search directly for the corresponding page, such as "Page 255", to view the errata on that page.

## Page V

- typo
  4.3 channel base structure -> channel `underlying` structure.

## Page 9

- Extra comma

<img width="928" alt="image" src="https://user-images.githubusercontent.com/7698088/168478109-96352e26-48f6-4001-9a1d-4be4fb63fae8.png">

- Missing parenthesis

<img width="721" alt="image" src="https://user-images.githubusercontent.com/7698088/167523651-7bfd8efc-a499-4a57-b9e1-7a1a83adb1e5.png">

## Page 13

- Call the deferproc function

<img width="909" alt="image" src="https://user-images.githubusercontent.com/7698088/168234622-42fdb525-026d-42a8-af9e-31b92374f9ec.png">

## Page 27

- A formal parameter is a copy of the actual argument

<img width="850" alt="image" src="https://user-images.githubusercontent.com/7698088/170994248-7dbb1f1d-1707-42c5-8ac6-cf532128abfe.png">

## Page 32

- s/hamp/hmap

<img width="909" alt="image" src="https://user-images.githubusercontent.com/5498964/168425490-826e0972-c550-4892-9a23-f64acdbd1aa4.png">

## Page 35

- Return the zero value of the value type

<img width="946" alt="image" src="https://user-images.githubusercontent.com/7698088/168294619-a14a96a5-a61b-4169-8c53-5f205ee075f9.png">

## Page 64

- Figure 4-3 description is incorrect

<img width="755" alt="image" src="https://github.com/user-attachments/assets/f0050bf1-988f-4506-949b-1fb0e8d0b190" />

## Page 73

- Example code and output correction

Example code:

```golang
type Student struct {
	name string
	age  int
}

var s = Student{name: "qcrao", age: 18}
var g = &s

func modifyUser(pu *Student) {
	fmt.Println("modifyUser received value:", pu)
	pu.name = "Old Old qcrao"
	pu.age = 200
}

func printUser(u <-chan *Student) {
	time.Sleep(2 * time.Second)
	fmt.Println("printUser get:", <-u)
}

func main() {
	c := make(chan *Student, 5)
	c <- g
	fmt.Println(g)
	// modify g
	g = &Student{name: "Old qcrao", age: 100}
	go printUser(c)
	go modifyUser(g)
	time.Sleep(5 * time.Second)
	fmt.Println(g)
}

```

Output:

```shell
&{qcrao 18}
modifyUser received value: &{Old qcrao 100}
printUser get: &{qcrao 18}
&{Old Old qcrao 200}
```

- Variable labels in the figure are incorrect:

<img width="822" alt="image" src="https://user-images.githubusercontent.com/5498964/168426034-165dfb6b-5142-43df-850e-063d7a18b574.png">

## Page 76

- The IsClosed function returns false

<img width="1187" alt="image" src="https://user-images.githubusercontent.com/7698088/165060080-fc5d069f-35f3-4e4e-aaf9-f2c359ea65a6.png">

## Page 89

- Extra classifier character

<img width="976" alt="image" src="https://user-images.githubusercontent.com/7698088/168477280-a32572ce-59ca-4bef-a4b8-dabf29c09447.png">

## Page 112

- The description is incorrect when n == 5

<img width="924" alt="image" src="https://user-images.githubusercontent.com/7698088/167293610-c62635e2-e52a-470c-b9fd-e7ca56331581.png">

## Page 113

- The context package structure/function table description is incorrect

<img width="632" alt="image" src="https://user-images.githubusercontent.com/7698088/167293763-781c293e-7a0c-4f72-b083-1356cf1e5afb.png">

## Page 117

<img width="836" alt="image" src="https://github.com/user-attachments/assets/52e4cc4f-4978-4b42-8cdc-71727de35700" />

## Page 122

- Extra String method code

<img width="1147" alt="image" src="https://user-images.githubusercontent.com/7698088/226241857-602b4d87-ade1-4bdc-a973-9d7ece991ec6.png">

## Page 131

- Remove the redundant description

<img width="1000" alt="image" src="https://user-images.githubusercontent.com/7698088/175322427-13da90eb-700a-45d9-8a20-3c15f8ae4ba5.png">

## Page 132

- ![](https://raw.githubusercontent.com/qcrao/blog/master/pics20231130182154.png)

## Page 141

- The interface chapter description is incorrect

<img width="744" alt="image" src="https://user-images.githubusercontent.com/7698088/174421449-8e81b69d-95db-4472-9c6b-e5bb7f1a11a5.png">

## Page 174

- Figure labels are incorrect

<img width="964" alt="image" src="https://user-images.githubusercontent.com/7698088/168816746-59a6683c-c6e5-4a83-951d-13ff2a25aedb.png">

## Page 186

- The description about M is incorrect:

<img width="1025" alt="image" src="https://user-images.githubusercontent.com/7698088/168823052-85522c94-5f77-4f99-bb56-c5bbb44cb679.png">

Replace the two paragraphs inside the red box above with:

> The Go scheduling loop can be seen as a "producer-consumer" process.

> The producer side is the go func()... statement we write, which creates a goroutine. The consumer is M. All Ms continuously execute the scheduling loop: find a runnable goroutine, run it, then find the next goroutine...

> The number of Ps is fixed; it equals GOMAXPROCS and is created at process startup. As the program runs, more goroutines are created. Ms are then created to execute goroutines. The number of Ms has no fixed rule; it depends on the number of goroutines.

- Extra negation character

<img width="1117" alt="image" src="https://user-images.githubusercontent.com/7698088/226796514-82eab03f-7214-4a4a-9584-306e01ca8072.png">

## Page 191

- "memory" misspelled

<img width="779" alt="image" src="https://user-images.githubusercontent.com/7698088/178105292-5737eb90-d2b0-43f5-8c1b-5558a5116aca.png">

## Page 192

- s/_Grunnale/_Grunnable

<img width="632" alt="image" src="https://user-images.githubusercontent.com/5498964/168425331-2518fbb8-4b6b-4a40-ba69-b2e8e91659ac.png">

## Page 211

- Figure 12-19 m0 label is incorrect

<img width="768" alt="image" src="https://user-images.githubusercontent.com/7698088/167159386-d56ae249-b1fe-4b80-87a6-a7134031c27e.png">

## Page 235

- notewakeup wake-up

<img width="1169" alt="image" src="https://user-images.githubusercontent.com/7698088/172192016-78934c54-8b1c-42ed-8349-64582bc0ca93.png">

## Page 240

- In section 12.14.1, replace "At this time the G bound to P is making a system call and cannot execute other Gs" with "At this time the M bound to P is making a system call and cannot execute other Gs".

## Page 255

- Figure 13-3 label is incorrect, as shown below

<img width="552" alt="image" src="https://user-images.githubusercontent.com/7698088/164480491-2322a633-8fdf-41fa-9fa0-06ec82680188.png">

## Page 258

- The formula under Table 13-1 for different levels of waste is incorrect

<img width="868" alt="image" src="https://user-images.githubusercontent.com/7698088/164685097-518683e5-8a8b-4f6b-9e04-5f2952d8cea9.png">

## Page 298

- GC time reduced to 300us

<img width="857" alt="image" src="https://user-images.githubusercontent.com/7698088/169967864-e5531d4f-930e-45b0-b6ea-2cb52c102f12.png">

## Page 306

- Figure 14-19 label is incorrect

<img width="717" alt="image" src="https://user-images.githubusercontent.com/7698088/169996067-efecda48-35e6-4b00-8314-5266d68b849f.png">
