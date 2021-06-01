# Steps to uninstall

## Step One: Uninstall Company communicator User Application
Required user role: Any user

1. Go to the Company communicator app in the left action bar of Teams. 
2. Click Uninstall  
![image.png](./.attachments/image-312d46a1-cce3-42fb-aab2-13a08570d65e.png)

## Step Two: Uninstall Company communicator Author Application

1. Go to the Company communicator Author app in the teams channel. 
2. Click on Company communicator tab.
3. Click Remove

![image.png](./.attachments/image-77ab2ea6-75aa-476e-aabf-68009762a8b0.png)

## Step Three: Uninstall apps from Teams App Catalog
_Required user role: Teams Administrator_
1. Open Teams Admin Center 
2. Go to "Teams apps" => "Manage apps" in left navigation panel. Find "Company communicator" app using search.
![image.png](./.attachments/image-2e27beb7-321c-4ee0-83e0-d63da21f57c0.png)
3. Open app by clicking on the app name and delete it using Delete button as on the screenshot below:
![image.png](./.attachments/image-19027576-44d4-41ba-8132-4f4cb9da8fc5.png)

## Step Three:	Remove Azure resources
_Required user role: Resource group owner + AAD App owner_
1. Open Azure Management Portal 
2. Open Resource groups.
3. Find resource group which was used during deployment and remove all resources created there by deployment script or delete the resource group:
![image.png](./.attachments/image-1a1ae798-2b4e-494f-9dcd-0382819dd666.png)
4. Go to Azure Active Directory -> App registrations -> Owned applications. Find "Company communicator" and "Company communicator Author" in the list, and remove them.
