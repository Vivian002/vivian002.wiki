
### **1. login**
mysql -u username -p -h host databasename

### **2. MariaDB Search**
**show databases;<br>**
+--------------------+<br>
| Database           |<br>
+--------------------+<br>
| information_schema |<br>
| mysql              |<br>
| performance_schema |<br>
| test               |<br>
+--------------------+<br>

**use test; //use database**

**create table board (id integer primary key, title varchar(16) default 'none');**

**show tables;<br>**
+----------------+<br>
| Tables_in_test |<br>
+----------------+<br>
| board          |<br>
| t1             |<br>
| t2             |<br>
+----------------+<br>

**>>desc board; //describe table<br>**
+-------------+-------------+------+-----+---------+-------+<br>
| Field       | Type        | Null | Key | Default | Extra |<br>
+-------------+-------------+------+-----+---------+-------+<br>
| id          | int(11)     | NO   | PRI | NULL    |       |<br>
| title       | varchar(16) | YES  |     | none    |       |<br>
| description | text        | YES  |     | NULL    |       |<br>
+-------------+-------------+------+-----+---------+-------+<br>

**>>select * from board;**<br>
+----+-------------+-------------+<br>
| id | title       | description |<br>
+----+-------------+-------------+<br>
|  0 | hellow word | NULL        |<br>
+----+-------------+-------------+<br>


### **3. Insert**
alter table board add title varChar(16);<br>
insert into board (id, title, description )
-> VALUES (2, "Lair of Bones", 2); 

### **4. revision**
rename table [oldBoardName] to [newBoardName] //table name change<br>
alter table board change [oldFieldName] [newFieldName] [Type] //Field name change<br>
alter table board modify [FieldName] [newType] //Type modify<br>
update board set Title = "The Hobbit" where id= 0;

### **5. Delete**
drop table //delete table<br>
delete from board where id=0; //delete record

### **6. Number of records**
select count(1) from board; //number of records in the table<br>
+----------+<br>
| count(1) |<br>
+----------+<br>
|        3 |<br>
+----------+<br>


