import os
import time

print('Please wait..... ')
time. sleep(3)
rooms = []
def add_room():
    os.system('cls' if os.name == 'nl' else 'clear')
    room = int(input("Enter the room number: "))
    user = input('Enter the user name: ')
    print('Please wait....')
    time.sleep(2)
    
    rooms. append(room)
    with open('Hotel2.txt',  'a') as file:
        file.write(f'The room number is: {room}\nThe user name is: {user}\n____________________\n')
        os.system('cls' if os.name == 'nl' else 'clear')
        print('The room is added successfully')
def show_rooms():
        os.system('cls' if os.name == 'nl' else 'clear')
        print('Preparing the available rooms...')
        time.sleep(3)
        os.system('cls' if os.name == 'nl' else 'clear')
        print('The result is: ')
        with open('Hotel2.txt', 'r') as file:
            file_read = file.read()
            print(file_read)
            
def clear_rooms():
        os.system('cls' if os.name == 'nl' else 'clear')
        print('Are you sure you will remove all rooms')
        user = input('').lower().strip()
        if user== 'yes':
            print('please wait.....')
            time.sleep(3)
            with open('Hotel2.txt', 'w') as file:
                os.system('cls' if os.name == 'nl' else 'clear')
                print('All rooms has been cleare')
        else:
            print('Okay')
        
def remove_room():
            choice = int(input('Do you want to show the available rooms: (yes or no)')).lower().strip()
            if choice == 'yes':
                print('please wait...')
                time.sleep(3)
                show_rooms()
                remove_number = int(input('Enter the number of room: '))
                print('Wait....')
                time.sleep(2)
                if remove_number in rooms:
                    rooms.remove(remove_number)
                    
                else:
                    print('The number is not our system')
                    os.system('cls' if os.name == 'nl' else 'clear')
                  
            elif choice == 'no':
                       print('Okay')
            else:
                       print('Invalid choice')
def exit():
    os.system('cls' if os.name == 'nl' else 'clear')
    print('Thanks')
while True:
    print('1-Add room\n2-Show rooms\n3-Clear rooms\n4-remove rooms\n5-Exit')
    user_choice = int(input('Enter your choice: '))
    if user_choice == 1:
         add_room()
         if room in rooms:
            print('The room is already booked')
            break
    elif user_choice == 2:
         show_rooms()
    elif user_choice == 3:
         clear_rooms()
    elif user_choice == 4:
         remove_room()
    elif user_choice == 5:
          exit()
                       
    else:
          print('Invalid choice')
                       