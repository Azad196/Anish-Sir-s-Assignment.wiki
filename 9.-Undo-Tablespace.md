## 1. How to add undo datafile with size 1GB?
### Ans : Let’s create “undotbs03.dbf’ undo datafile.
 
<img width="940" height="117" alt="image" src="https://github.com/user-attachments/assets/c0c4bf86-656b-4a37-a91e-57c063b2e94e" />


## 2. How to check undo retention parameter at Database level?
### Ans : At Database level, we have two ways.
### Using ‘show parameter’,
 
<img width="850" height="190" alt="image" src="https://github.com/user-attachments/assets/f09191d3-87a2-40f9-a51f-7a0b12c6de7c" />


### Using ‘v$parameter’,
 
<img width="756" height="203" alt="image" src="https://github.com/user-attachments/assets/4d9e1b45-0f9b-433b-9b0b-61acf223fd6a" />


## 3. How to increase undo retention policy for 1 day?
### Ans : We can increase the retention policy for 1 day.
### 1 day = 24 x 60 x 60 = 86400 seconds
 
<img width="751" height="95" alt="image" src="https://github.com/user-attachments/assets/6fe2de33-451b-4323-930a-7b7c5137b5d0" />


### To verify,
 
<img width="753" height="191" alt="image" src="https://github.com/user-attachments/assets/a94daaea-b46b-47b0-a643-5f06f7bc9d29" />


## 4. Commands to check undo tablespace utilization?
### Ans : 

<img width="1032" height="198" alt="image" src="https://github.com/user-attachments/assets/47ee9299-00a2-4ecd-bcce-b7d378adc77f" />

<img width="1162" height="152" alt="image" src="https://github.com/user-attachments/assets/bf46fe39-b77c-40f7-8edb-4f879cc1f418" />

## 5. How to Drop undo datafile?
### Ans : When trying to drop this datafile, it gives error
 
<img width="896" height="203" alt="image" src="https://github.com/user-attachments/assets/aaf94326-38ea-4e81-9b7a-7753b4c4e89f" />

### On checking, this UNDOTBS3 is orphaned tablespace.
### To check
 
<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/f35cd07b-9290-4963-be44-811db110fff4" />

### To fix this, 
 
<img width="940" height="96" alt="image" src="https://github.com/user-attachments/assets/dcb4b87d-fef1-471f-9d63-173282767386" />

<img width="885" height="108" alt="image" src="https://github.com/user-attachments/assets/c65452ae-1f8b-4ce6-99f3-1bdaebf6cbde" />

 

### Tablespace is now dropped.
### To verify,

<img width="940" height="124" alt="image" src="https://github.com/user-attachments/assets/ba6bddf2-c480-48e6-9f1e-7b3e057b8d6b" />
