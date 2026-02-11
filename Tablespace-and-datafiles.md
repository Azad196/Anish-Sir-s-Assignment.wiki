## 1. Create a tablespace sha_tb01?
### Ans : 
 
<img width="940" height="114" alt="image" src="https://github.com/user-attachments/assets/aa89abcc-8d13-490f-8860-6937993ecdf8" />


## 2. Create a datafile named as shadb01.dbf in ‘/opt/stage/shadb01.dbf’ with size 2GB?
### Ans : To create this datafile, the tablespace must be present in that location.
### Let’s first move to “opt” location.
 
<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/2428293d-e4ea-4cf1-b7a6-a843a67ee179" />

### On checking, there is no “stage” file exist.
### So, first we need to create this but from “root” user.

 
<img width="644" height="83" alt="image" src="https://github.com/user-attachments/assets/699a664c-1a54-4fcf-b67e-2dbd281a12c7" />

### Now, we are in “root” user.
### Let’s create “stage” directory.
 
<img width="923" height="194" alt="image" src="https://github.com/user-attachments/assets/5674c8d4-f935-477b-a6e6-f2296bbef38b" />

### Now, to create datafile, the tablespace must be present.
### For that, we need to change the ownership from “root” to “oracle”
 
<img width="940" height="174" alt="image" src="https://github.com/user-attachments/assets/18cd6226-733c-4c2c-ab0c-5b6841fedfb1" />


### Now, we need to create the Tablespace, which will create datafile automatically.
 
<img width="940" height="100" alt="image" src="https://github.com/user-attachments/assets/b66033ee-a05f-4369-8ff9-21a12df44655" />


## 3. How to resize datafile shadb01 to 4G?
### Ans : 
 
<img width="884" height="165" alt="image" src="https://github.com/user-attachments/assets/847dbd19-179f-4dea-97b4-7783dd92ce36" />


## 4. How to check list of datafiles and tablespaces in database?
### Ans : To views these information, we have two views i.e “v$” view and “dba” view.

### Here we are using “dba” view to check list of datafiles.
### For Datafile, we need to use “dba_data_files”
 
<img width="940" height="224" alt="image" src="https://github.com/user-attachments/assets/58ad9002-33b6-40de-84dd-e42de80b9bc6" />


### For Tablespace, we need to use “dba_tablespaces”
 
<img width="923" height="450" alt="image" src="https://github.com/user-attachments/assets/f4fdcf64-d593-4e12-b82b-aa4e31255604" />


## 5. Command to check tablespace utilization (%free, %used)?
### Ans : For this, we can use another view where we can get these details i.e
### “dba_tablespace_usage_metrics”
 
<img width="808" height="440" alt="image" src="https://github.com/user-attachments/assets/a8581733-7d1e-4474-81d5-c7605de8a293" />


## 6. How will you check the number of datafile and its size which belongs to specific tablespace?
### Ans : There are basically 2 questions.
### First let us check for the total number of datafile.
 
<img width="595" height="226" alt="image" src="https://github.com/user-attachments/assets/e32e2f14-c95c-49f1-a325-511968f9e411" />


### Now, let us check datafile size for each tablespace
 
<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/f64dc0a5-83cf-4aea-a658-ed8281f73f58" />


## 7. How to Drop non default datafile?
### Ans : When trying to drop this datafile, it gives error
 
<img width="940" height="151" alt="image" src="https://github.com/user-attachments/assets/ae477359-0e6c-4830-bd8d-665410b369a3" />


### To fix this, we need to make it “offline” and then we will able to Drop.
 
<img width="940" height="123" alt="image" src="https://github.com/user-attachments/assets/4926a3a8-b3d3-45db-b649-4410cc08e13a" />

<img width="940" height="122" alt="image" src="https://github.com/user-attachments/assets/87750473-de9f-490f-96b0-d256a5b1a78e" />

 
### To verify,
 
<img width="940" height="262" alt="image" src="https://github.com/user-attachments/assets/597016fd-6870-4e35-be15-70845f19fae5" />