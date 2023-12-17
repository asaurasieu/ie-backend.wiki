Instructions to run backend 

Make sure to create a python venv environment to debug the app. 
Configure launch.json file with README requirements 
Run python pytest for testing 
python -m pytest --cov=iebank_api -v
Make sure the .db file is created as well as the .vscode file. 

<img width="163" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/aeb83c7a-9bd3-4d08-88b8-eb3887588ff5">


Make sure when you debug the python app make to breakpoints one in the _init_.py file and another in the app.py file, when debugging the app.py will open the environment and then it will give you a local url with the port https:127//port550  to see if the backend is running. 

Breakpoints in the _init_.py

<img width="260" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/45ee4444-0297-4c66-b63b-d7b083619c31">


Breakpoint in the app.py 

<img width="256" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/d55b85bc-7a5a-46e7-b8a3-5e7c6a89b51d">


Two python test / functional and unit 

<img width="247" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/e1e1f3b0-7168-4283-868a-079ef6308730">

Unit test structure: 

`def test_delete_account():`
    `"""`
    `GIVEN a list of Accounts`
    `WHEN an Account is deleted`
    `THEN ensure the Account is removed from the list`
    `"""`
    `# Create a sample list of accounts`
    `accounts = [`
        `Account('John Doe', '€', 'Spain'),`
        `Account('Jane Smith', '$', 'USA'),`
        `Account('Alice Johnson', '¥', 'Japan')`
    `]`
   
    `# Choose an account to delete`
    `account_to_delete = accounts[1]`
   
    `def delete_account(accounts):`
        `accounts.remove(account_to_delete)`


    `# Delete the account`
    `delete_account(accounts)`
   
    `# Ensure the account is removed from the list`
    `assert account_to_delete not in accounts`



`def test_get_account():`
    `"""`
    `GIVEN a list of Accounts`
    `WHEN an Account is retrieved by account number`
    `THEN ensure the correct Account is returned`
    `"""`
    `# Create a sample list of accounts`
    `accounts = [`
        `Account('John Doe', '€', 'Spain'),`
        `Account('Jane Smith', '$', 'USA'),`
        `Account('Alice Johnson', '¥', 'Japan')`
   `]`
   
    `# Choose an account to retrieve`
    `account_number = accounts[1].account_number`


   
`def get_account(account_number):`
    `# Retrieves an account from the list of accounts based on the account number.`
    `# Returns None if the account is not found.`
   
        `for account in accounts:`
            `if account.account_number == account_number:`
                `return account`
        `return None`
   
    `# Retrieve the account`
    `retrieved_account = get_account(account_number)`
   
    `# Ensure the correct account is returned`
    `assert retrieved_account == accounts[1]`



Functional test 

<img width="434" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/319f6a3c-f39c-4138-bbe7-96d086468de8">


Command to debug the app 

`Ctrl` + `Shift` + `D` to switch to debug environment 
Fn - F5 

Command to activate the environment 

.venv\Scripts\activate

Add this to activate the SQLAlchemy module that signals to your .db file. 

<img width="425" alt="image" src="https://github.com/asaurasieu/ie-backend/assets/118003485/34cb9478-2efb-4dba-8799-130a4f021b9e">


To run the test then follow this steps: 

1) Create the .venv environment if not already created 
2) Move to the created environment 
3) Install → pip install flake8 pytest
4) In case install Flask Alchemy again →  pip install SQLAlchemy
5) Run command for test → run: |  python -m pytest --cov=iebank_api -v
6) Once test are run take screenshot 
7) Deactivate environment → deactivate

