Welcome to the basic-java wiki!

# Code Smell

## Primitive Obsession 
**ปัญหาของการใช้ primitive แทนทุกสิ่งบนโลก**
**Primitive คือ ตัวแปรดังเดิมที่ภาษาโปรแกรมต่างนั้นมีให้ เช่น char, int, **
### สัญญาณและลักษณะของ Primitive Obsession
* การใช้ primitive แทนออปเจกต์เล็กๆ สำหรับบางงาน เช่น สกุลเงิน (Ex. String money = "$" + amount;)
* การใช้ค่าคงต่าง ๆ แทนส่วนของข้อมูลในโค้ดเช่น AUTH_USER_ADMIN = 1
* การใช้อาร์เรย์เก็บข้อมูลต่าง ๆ เช่นการเก็บข้อมูลของบุคคลโดยเก็บไว้ในอาร์เรย์ 
> `String[] person = new String[] person[0] = first_name person[1] = last_name`
  
### การแก้ไข
* ถ้าใช้ในการส่งเข้าไปเป็น method parameters ควรจะทำการ Parameter Object หรือ ทำการส่งเข้าไปให้เป็นก้อนเดียวกัน
> เช่น totalAmountIn(date start_date, date end_date) => totalAmountIn(date DateRange)
* ถ้ามีข้อมูลที่ซับซ้อนหรือว่าจะทำการใช้ข้อมูลค่าในโค้ด ควรจะทำการ Replace code with Class/Subclass หรือ Replace code with State/Strategy
> เช่น class Employee { isEngineer:int, isSales:int} => class Engineer extend Employee {} and class Sales extend Employee {}
* หากจะใช้อาร์เรย์ในการเก็บค่าตัวแปรต่าง ๆ ให้เปลี่ยนไปใช้แบบคลาสแทน
> เช่น `String[] person = new String[] person[0] = first_name person[1] = last_name`
> เปลี่ยนเป็น
> Person person = new Person() 
> person.setFirstName("First Name")
> person.setLastName("Last Name")

***
# Reference 
> https://sourcemaking.com/refactoring/smells/primitive-obsession