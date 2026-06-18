# Code-Alpha-task-2#include <iostream>
#include <fstream>
#include <string>
using namespace std;


void registerUser()
{
    string username, password;
    string fileUsername, filePassword;
    bool userExists = false;

    cout << "\n===== User Registration =====" << endl;

    cout << "Enter Username: ";
    cin >> username;

    cout << "Enter Password: ";
    cin >> password;

        if (username.empty() || password.empty())
    {
        cout << "Username or Password cannot be empty!" << endl;
        return;
    }
    ifstream readFile("users.txt");

    while (readFile >> fileUsername >> filePassword)
    {
        if (username == fileUsername)
        {
            userExists = true;
            break;
        }
    }

    readFile.close();

    if (userExists)
    {
        cout << "Username already exists! Try another one." << endl;
        return;
    }

    
    ofstream writeFile("users.txt", ios::app);

    writeFile << username << " " << password << endl;

    writeFile.close();

    cout << "Registration Successful!" << endl;
}


void loginUser()
{
    string username, password;
    string fileUsername, filePassword;
    bool loginSuccess = false;

    cout << "\n===== User Login =====" << endl;

    cout << "Enter Username: ";
    cin >> username;

    cout << "Enter Password: ";
    cin >> password;

    
    ifstream readFile("users.txt");

    while (readFile >> fileUsername >> filePassword)
    {
        if (username == fileUsername && password == filePassword)
        {
            loginSuccess = true;
            break;
        }
    }

    readFile.close();

    
    if (loginSuccess)
    {
        cout << "Login Successful! Welcome " << username << endl;
    }
    else
    {
        cout << "Invalid Username or Password!" << endl;
    }
}


int main()
{
    int choice;

    do
    {
        cout << "\n========== Login & Registration System ==========" << endl;
        cout << "1. Register" << endl;
        cout << "2. Login" << endl;
        cout << "3. Exit" << endl;

        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice)
        {
            case 1:
                registerUser();
                break;

            case 2:
                loginUser();
                break;

            case 3:
                cout << "Exiting Program..." << endl;
                break;

            default:
                cout << "Invalid Choice! Try Again." << endl;
        }

    } while (choice != 3);

    return 0;
}
