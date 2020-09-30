# Carrier - Project and users

Within a single Сarrier instance you may have several projects. 
Tests, reports, and artifacts are only available for a specific project.
This is convenient when several teams are working with a single instance of Carrier or you have to test different applications.

To create a project you need to login as superadmin user (by default username/password is user/user - it is recommended 
to change the password in keycloak. See below) and click Add Project button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Create_project.png)

Then you need to set project name and project lead. And select a project package, or set limitation manually.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Project_config.png)

After that click Save button. It takes some time to create a project (10-30 seconds).

You will be redirected to the projects page, where you can find your project and project_id.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Projects_page.png)

Next step is to create project users in keycloak. Open <Carrier_URL>/auth in your browser and navigate to the admin console.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Admin_console.png)

Login as carrier/carrier. After that it is recommended to change the password in Manage account menu.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Manage_account.png)

Then navigate to the Groups in the left menu and create a new group with name == project_id

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Groups.png)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Create_group.png)

After that you can create project users and assign them to the project group. Navigate to the Users in the left menu

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Users.png)

Click Add user button and fill required field - username. Then click save button.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Add_user.png)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/User_form.png)

Next step is to set the user's password and assign the user to the project group.

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/User_password.png)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/User_group.png)

Also, there you can change password for the superadmin user (user/user)

The last thing - is to generate an Auth token for the project.
Open <Carrier_URL> in your browser and navigate to the secrets menu. Then click Generate access token button

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Secrets.png)

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Generate_access_token.png)

After that you have to login as project user and you will be redirected to the page with Offline Access Token. 
Click Add to secrets button

![alt text](https://raw.githubusercontent.com/carrier-io/carrier-io/master/images/Token_page.png)
