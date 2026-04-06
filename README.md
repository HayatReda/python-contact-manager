# python-contact-manager
# Python Contact Manager

A simple **console-based contact management system** built with Python.  
This project demonstrates the use of dictionaries, functions, loops, and input validation to manage contacts efficiently.

## 🚀 Features
- Add new contacts
- Search for existing contacts
- Update contact information (email or phone)
- Delete contacts
- Display all saved contacts
- Input validation with limited attempts
- Clean and modular code structure

## 🛠️ Technologies Used
- Python 3
- Built-in data structures (dictionary)
- Command Line Interface (CLI)

## 📚 What I Learned
- Structuring a Python program using functions
- Validating user input safely
- Working with nested dictionaries
- Managing program flow with loops and conditions

## 📌 Future Improvements
- Save and load contacts using JSON
- Add a graphical user interface (GUI)
- Improve email and phone number validation
- Refactor using Object-Oriented Programming (OOP)

## ▶️ How to Run
```bash
python main.py




Contacts={
    "Rida":{
        "Phone":"0642438984",
        "Email":"hkingreda@gmail.com"

    }
}

def check_name(name):
    att = 3
    while att>0:
        if name in Contacts:
            return name
        name =input("The name doesn't exist ,please try again :").strip().title()
        att -=1
    return None

def check_not_name(name) :
    att=3
    while att > 0 :
        if name not in Contacts:
            return name
        name=input("The name already exists enter an other name :").strip().title()
        att-=1

    return None






def add_contact(name,phone,email):
    Contacts[name]={
     "Phone":phone,
      "Email":email
    }
    print("The operation done successfully")


def search_contact(name):
    print(f"{name}:")
    phone=Contacts[name]["Phone"]
    email=Contacts[name]["Email"]
    print(f"Email :{email}")
    print(f"Phone :{phone}")


def update_contact(name):
    while True :
        print("what do you want to change ?")
        print("1.Email")
        print("2.Phone number")
        choice=input("Choose one option :")
        if choice =="1":
            email=input("Enter the new email :")
            Contacts[name]["Email"]=email
            print("The operation done successfully")
            break
        elif choice =="2":
            phone = input("Enter the new phone number :")
            Contacts[name]["Phone"] =phone
            print("The operation done successfully")
            break
        else :
            print("Choose a valid option !")



def delete_contact(name):
    del Contacts[name]
    print("The operation done successfully")




def show_contacts():
    if not Contacts :
        print("No contacts found !!")
        return

    for name,info in Contacts.items():
        print(name,": ")
        for key ,values in info.items():
            print(f"{key}:{values}")




def main ():
    while True :
        print("\n............................Contacts...............................")
        print("1.Add contact")
        print("2.Search contact")
        print("3.Update contact")
        print("4.Delete contact")
        print('5.Show all contacts')
        print("6.Exit")
        choice=input("Choose an option :")
        if choice =="1" :
            name=input("Enter a name :").strip().title()
            name=check_not_name(name)
            if name is None :
                print("operation cancelled !!")
                continue
            email=input("Enter an email :")
            phone=input("Enter a phone number :")
            add_contact(name,phone,email)
        elif choice == "2":
            name=input("Enter a name :").strip().title()
            name=check_name(name)
            if name is None :
                print("The operation cancelled !!")
                continue
            search_contact(name)
        elif choice == "3" :
            name = input("Enter a name :").strip().title()
            name=check_name(name)
            if name is None:
                print("The operation cancelled !!")
                continue
            update_contact(name)
        elif choice == "4" :
            name = input("Enter a name :").strip().title()
            name=check_name(name)
            if name is None:
                print("The operation cancelled !!")
                continue
            delete_contact(name)
        elif choice == "5":
            show_contacts()
        elif choice == "6" :
            print("Thank you for visiting us (-_-)")
            break
        else :
            print("Enter a valid choice !!")





if __name__ == "__main__":
    main()
