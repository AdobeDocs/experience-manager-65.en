---
title: AEM Forms JEE Patch Installer
description: Learn how to use AEM Forms JEE Patch Installer to fix issues in AEM 6.5 Forms components.
content-type: reference
exl-id: 6b17472b-9226-4319-b305-4dba862d21af
hide: true
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# AEM Forms JEE Patch Installer {#aem-forms-jee-patch-installer}

>[!NOTE]
>
>[Contact Support](https://experienceleague.adobe.com/?support-solution=General&support-tab=home#support) for more information or to obtain the patch.

## About the patch installer {#about-the-patch-installer}

The AEM 6.5 Forms JEE patch installer includes all fixed issues for all components of AEM 6.5 Forms JEE available until the release of this patch. See the latest  [Service Pack Release Notes](release-notes.md) for a complete list of fixed issues.

## Prerequisites to installing the patch {#prerequisites-to-installing-the-patch}

* AEM 6.5 Forms

## Install and configure the patch {#installing-and-configuring-the-patch}

1. Take a backup of the &lt;*AEM_forms_root*&gt;/deploy folder. It is required if you decide to uninstall the quick fix.
1. Stop your application server.
1. Extract the patch installer archive file to your hard drive.
1. In the directory named according to the operating system that you are using:

    * **Windows** 
      Navigate to the appropriate directory on the installation media or folder on your hard disk where you copied the installer, and double-click the aemforms65_cfp_install.exe file.

      * (Windows 32-bit) `Windows\Disk1\InstData\VM`
      * (Windows 64-bit) `Windows_64Bit`\ `Disk1\InstData\VM`

    * **Linux&reg;** 
      Navigate to the appropriate directory, and from a command prompt, type `./aem65_cfp_install.bin`.

      * (Linux&reg;) `Linux/Disk1/InstData/NoVM`

   This launches an install wizard that guides you through the installation.

1. On the Introduction panel, click **[!UICONTROL Next]**.
1. On the **Choose Install Folder** screen, verify that the default location displayed is correct for your existing installation, or click **[!UICONTROL Browse]** to select the alternate folder where AEM Forms is installed, and click **[!UICONTROL Next]**.
1. Read the Quick Fix Patch Summary information and click **[!UICONTROL Next]**.
1. Read the Pre-Installation Summary information and click **[!UICONTROL Install]**.
1. When the installation is complete, click **[!UICONTROL Next]** to apply the quick fix updates to your installed files.  

1. **[For Windows only]:** Do the following:
   * Either deselect the **Start Configuration Manager** option before you click **[!UICONTROL Done]**. Run **Configuration Manager** by using the **ConfigurationManager.bat** file in `[aem-forms root]\configurationManager\bin`. 

   * Or deselect the **Start Configuration Manager** option before you click **[!UICONTROL Done]**. Before running **Configuration Manager** using **ConfigurationManager.exe** or **ConfigurationManager_IPv6.exe**, navigate to *`<AEMForms_Install_Dir>\configurationManager\bin`* directory and replace the **ConfigurationManager.lax** and **ConfigurationManager_IPV6.lax** with the latest [ConfigurationManager.lax](/help/assets/ConfigurationManager.lax) and [ConfigurationManager_IPV6.lax](/help/assets/ConfigurationManager_IPv6.lax) files, Search, and replace **axis-1.4.1.1.jar** with **axis-1.4.1.2.jar** in these two files.

   >[!NOTE]
   >
   >Using **ConfigurationManager.bat** file helps you to avoid updating name of .lax files manually.
   >

1. **[For Unix-based only]:** 
    
   * The system selects the **Start Configuration Manager** check box by default. Click **[!UICONTROL Done]** to run the Configuration Manager instantly or to run **Configuration Manager** later, deselect the **Start Configuration Manager** option before you click **[!UICONTROL Done]**. You can start **Configuration Manager** later using the appropriate script in the `[AEM_forms_root]/configurationManager/bin` directory.
  
1. Depending on your application server, choose one of the following documents and follow the instructions in the *Configuring and Deploying AEM Forms* section.

    * [Installing and Deploying AEM forms for JBoss&reg;](https://www.adobe.com/go/learn_aemforms_installJBoss_65)
    * [Installing and Deploying AEM forms for WebSphere&reg;](https://www.adobe.com/go/learn_aemforms_installWebSphere_65)

1. (JBoss&reg; only) After installing the patch and configuring the server, delete  tmp  and work directories of JBoss&reg; application server.

## Post-deployment configurations {#post-deployment-configurations}

### SAML configurations {#saml-configurations}

If you have SAML authentication configured and are experiencing issues with large IDP metadata, do the following after installing the patch:

1. Set the following system property in your application server:  
   `um.saml.enable.large.xml=true`
1. Restart the server.
1. Delete existing SAML auth providers and add them again for existing domains as described in SAML settings.

>[!NOTE]
>
> It is recommended to use the 'Ctrl + C' keyboard shortcut to stop the SDK. Restarting the AEM SDK using alternative methods, for example, stopping Java processes, causes inconsistencies in the AEM development environment.

## Impacted modules {#impacted-modules}

* Document Services  
* Document Security
* Foundation JEE

[Contact Support](https://experienceleague.adobe.com/?support-solution=General&support-tab=home#support)
