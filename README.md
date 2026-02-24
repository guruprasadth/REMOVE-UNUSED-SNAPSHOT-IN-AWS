
PROJECT NAME: REMOVE UNUSED SNAPSHOT (VOLUME DETACHED FROM EC2)

Service are used to build.

1.EC2(EBS)

2.Lambda

3.Eventbridge

ARCHITECTURE OF PROJECT
<img width="940" height="938" alt="image" src="https://github.com/user-attachments/assets/18b1d4be-e50c-48be-ab38-3bfa107642e8" /></br>





1.Create a volume and should not attach to ec2

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/d02f66bc-c01b-4571-b009-2dedfd325f1a" /></br>

 

2.Take a snapshot of volume

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/72ef0f27-d45e-469b-b54c-027192cfa6cd" /></br>

 
3.Details view of snapshot (like snapshot ID attached to volume ,that is not attached to ec2) 

 <img width="940" height="579" alt="image" src="https://github.com/user-attachments/assets/790d084c-e030-4d9f-a2dc-cadb159db89d" /></br>

 <img width="940" height="585" alt="image" src="https://github.com/user-attachments/assets/35d129fd-c3e0-4db6-ba18-cdf9027112c3" /></br>


4.Create a function in lambda 

4a.Code to run

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/8bf22f33-169a-4423-9f71-3abfde64739d" />

 
4b.Test the code 

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/ab687b16-21fa-4557-8ccd-9b69e5442656" /></br>

 
5.Configure attach a role for the lambda service to ec2 service with permission which user to acces.

 <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/ab4c48c7-4be5-4527-bb44-39407aa6836b" /></br>


6.Output of test and snapshot

Snap ID:

<img width="940" height="137" alt="image" src="https://github.com/user-attachments/assets/67e56af4-1a69-4a95-a81b-9c2a774f6782" /></br>

 
Test running successful :

<img width="940" height="162" alt="image" src="https://github.com/user-attachments/assets/6ac0b398-a677-4875-8da1-939aecbec51b" /></br>

 
Output in snapshot

<img width="940" height="238" alt="image" src="https://github.com/user-attachments/assets/a4cf9e5b-ef4b-4cc5-99b7-fb0b7427577f" /></br>

 
7.Eventscheduler to delete a snapshot at 10 am everyday

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/e0662e26-8779-42b8-b106-ab9530b463b3" /></br>

 Lambda trigger perfectly works.

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/2a11545e-ac7e-41e9-b477-8d5efa8a8c06" /></br>
