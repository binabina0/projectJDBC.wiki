Welcome to the projectJDBC wiki!
# Documentation for Application 

## 1.Program Description 

Program for inventory of school equipment.  It will be used by the director, supply manager, and delivery person. SQL database used.  

Structure:

 4 main types of packages:  

packages depending on user type 

package with classes for converting sql parameters into objects 

main app package 

resources, inside which init.sql 

                

 ### There are 6 tables in sql: 

Caretaker, director, delivery person: variables for username and password; 

Purchased, ordered, delivered with the variables  

serial_number,  

equipment_name,                     

category, quantity, 

price, 

delivery rate,  

total_price,  

date.  

 In the director / caretaker / deliveryman packages there are the main classes CRUDUtils, Director / Zavkhoz / Deliveryman and additional converter classes for obtaining lists from sql corresponding to queries.   

CRUDUtils performs methods for obtaining user passwords, obtaining lists of equipment in the form of sheets, searching by name or serial number, deleting, and adding equipment to the list.  

 In the Director/Zavkhoz/Delivery Man classes there are methods for converting into objects, displaying menus, receiving requests and providing responses to them.   

Thanks to the app class, you can select the user type, log in to your account, see the menu, send a request and receive a response. 

 

 

 

## 2.Technical Specification 

School inventory is intended to summarize information about equipment. Users of the program are the director, the supply manager, and the delivery person.  Depending on the account category, the corresponding menu opens.  Everyone will have their own access to the system using a login and password.  You need to execute the selected requests from the menu. 

 

### The account of the Zavkhoz 

1. The program starts and prompts you to enter the account type and type the keyword first. 

Example: 

To start the program, please enter the account type: 

Zavkhoz 

If the name of the account type does not match, the program ends with the words. 

Sorry, but we didn't find this type of account, please repeat 

 

2.Then it is suggested to enter a username and password and after successful authorization, the menu for the caretaker opens 

An example of a menu for a caretaker looks like this: 

Greetings, dear Caretaker! 

Please dial the menu number to work with the program, if you are done, then dial 8 

1. Show the entire list of school equipment 

2. Search for equipment. 

   1. By serial number 

       Write the serial number for the search:.. 

      (After which a list of equipment by serial number is displayed) 

    2.By name 

    Write the name of the equipment to search for:... 

    After which a list of equipment is displayed) 

3. Show the equipment report (Shows the entire list of equipment that is available with an indication of the copy and the year when it was purchased) 

4. Complete the equipment order: 

    Please write which equipment you would like to order: (Here the name of the equipment for the order is indicated, after which this specified 

name of the equipment is recorded in a separate file "Ordered equipment") 

5 View the list of ordered equipment (Shows the entire list of ordered equipment from the "Ordered Equipment" file) 

6. Delete the order 

    Which hardware would you like to remove?((Removes equipment from the "Ordered Equipment" file) 

7. Exit 

If the "Exit" option is selected, the program ends with the words: 

The program is completed, we will be glad to see you back 

 

### The Delivery account 

1. The program starts and suggests that the first thing to do is to keep the account type 

Example: 

To launch the program, please enter your account type and your keyword. >>> 

Delivery Man 

1.If the name of the account type does not match, the program ends with the words: 

Sorry, but we did not find this type of account, please repeat 

2.Then it is suggested to enter a username and password and after successful authorization, the menu for the deliverer opens 

An example menu for a deliverer looks like this: 

Greetings, dear Deliveryman 

Please dial the menu number to work with the program, if you are done, then dial 7: 

1. Show a list of delivery equipment (Shows a list of delivery equipment from the "Ordered Equipment" file) 

2. Show delivered equipment (Shows a list of delivered equipment from the "Delivered Equipment" file) 

3. Deliver the equipment 

What equipment was delivered? Enter the name of the equipment or its serial number (The name or serial number is entered in the file 

the equipment that was written by the deliverer and at the same time the record of this equipment is deleted from the "Ordered equipment" file) 

4. Show the number of delivered equipment. (Shows the number of delivered equipment from the "Delivered Equipment" file) 

5. Show the number of ordered equipment (Shows the number of equipment for delivery from "Ordered equipment") 

6. Show my earnings (Shows how much he received for each equipment from the "Delivered Equipment" file, the delivery rate can be 

set for his consideration) 

7. Exit (Exits the program) 

Menu selection >>> 

If the "Exit" option is selected, the program ends with the words:  

The program is completed, we will be glad to have you back. 

 

### Director 

1. The program starts and suggests that the first thing to do is to keep an account type and type a keyword 

Example. 

To start the program, please enter the account type:  

Director 

If the name of the account type does not match, the program ends with the words: 

Sorry, but we did not find this type of account, please repeat. 

 

2. Then you are prompted to enter your username and password and after successful authorization, the menu for the director opens. 

An example menu for the director looks like this: 

Greetings dear Director! 

Please dial the menu number to work with the program, if you are done, then dial 8- 

1. Show the list of equipment (Shows the list of equipment that is in the educational center) 

2. Show the number of equipment (Shows the number of equipment by category) 

Z. Show the equipment with the maximum quantity 

4. Show the equipment with the minimum quantity 

5. Show the purchase report on the equipment 

6. Exit (Exits the program) 

Menu selection: 

If the "Exit" option is selected, the program ends with the words.  

The program is completed, we will be glad to see you back 

 

 