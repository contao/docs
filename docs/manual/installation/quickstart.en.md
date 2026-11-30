---
title: "Install Contao - Quick start"
description: "The first steps to installing Contao with the Contao Manager."
aliases:
- /en/installation/quickstart/
weight: 15
---

We assume here that you want to install either the latest version or the [Long Term Support Version](https://docs.contao.org/manual/en/installation/update-contao/#long-term-support-versions) with the 
Contao Manager. This is the easiest and recommended way for beginners. Some hosting providers offer 1-click 
installations. However, for the best user experience, we recommend using the Contao Manager or the console.

This guide takes you step by step through the installation. You do not need any technical knowledge. It takes about
15 minutes. Most of that time, your server works on its own.

The [Contao Manager](../../installation/contao-manager/) is a small program that runs in your web browser. It
downloads Contao, installs it and sets it up with a few clicks.


## What you need

Before you start, make sure you have these three things. Your hosting provider offers them in its admin panel.

- **A domain with HTTPS.** The domain is your web address, for example `example.com`. HTTPS means that the connection
  to your website is encrypted. You see it as a lock symbol in the browser. Without HTTPS, the Contao Manager shows an
  orange bar with the text "Insecure Connection".
- **A folder `public` as the document root of the domain.** The document root is the folder on your server that
  the domain shows to visitors. In Contao, this is always the folder `public` inside your installation folder.
  Example: `example.com` points to `/www/example/public`. You set this in the admin panel of your hosting provider.
  Every Contao installation needs its own domain or subdomain.
- **An empty database.** A database is the place where Contao stores your pages, content and users. Contao needs a
  MySQL or MariaDB database. Create it in the admin panel of your hosting provider and write down the login data:
  the user name, the password, the server (often `localhost`) and the name of the database. You will need them in
  step 14.

You also need a program to upload files to your server, an FTP program such as FileZilla or Cyberduck. FTP is a
way to copy files between your computer and your server. Your hosting provider gives you the login data for it.

{{% notice note %}}
The Contao Manager needs PHP 8.1 or newer on your server. If your server has an older PHP version, the Contao Manager
downloads an older version of itself that still works with it. Then the features of the latest version are missing,
but you can still install and update Contao. See [system requirements](../../installation/contao-manager/#system-requirements)
for details.
{{% /notice %}}


## Step by step

### Download and start the Contao Manager

1. Open [contao.org/en/download.html](https://contao.org/en/download.html) in your browser and download the file
   `contao-manager.phar.php`. Do not rename it.
2. Open your FTP program and log in to your server.
3. Upload the file `contao-manager.phar.php` into the folder `public` of your installation.
4. Open the address `https://example.com/contao-manager.phar.php` in your browser. Replace `example.com` with your
   domain.
5. Wait a moment. The message "Installing Contao Manager ..." appears. The file downloads the latest Contao Manager,
   replaces itself with it and reloads the page. You do not have to do anything.

   After that you see the **Welcome** page of the Contao Manager.

### Create your Contao Manager account

{{% notice info %}}
This account is only for the Contao Manager. It is **not** the account you use later to log in to the Contao back
end.
{{% /notice %}}

6. Enter a user name in the field **Username**.
7. Click **Create Account**. Your device now asks you to create a passkey. A passkey is a login without a password:
   you confirm it with your fingerprint, your face, the PIN of your device or your password manager.

   ![The Welcome page with the Username field]({{% asset "images/manual/installation/en/welcomepage-contao-manager.png" %}}?classes=shadow)

   If you prefer a password, click the arrow next to the button **Create Account** instead.

   ![The arrow next to Create Account opens more options]({{% asset "images/manual/installation/en/manager-account-options.png" %}}?classes=shadow)

   Then click **Use password for login**, enter a password with at least 8 characters and click **Create Account**.

   ![Create the account with a password]({{% asset "images/manual/installation/en/manager-account-password.png" %}}?classes=shadow)

8. The screen **Two-factor authentication** appears. Two-factor authentication means that you need a second proof
   besides your login, a code from an app on your phone. It protects the Contao Manager better.

   ![Two-factor authentication]({{% asset "images/manual/installation/en/manager-two-factor.png" %}}?classes=shadow)

   Click **Setup Two-Factor Authentication**, scan the QR code with an authenticator app, enter the code from the app
   and click **Enable**. Or click **Skip Two-Factor Authentication**. The Contao Manager reminds you later.

### Check your server

9. The **System Check** starts. Wait until all lines have a green check mark. The Contao Manager checks the PHP
   version, finds the PHP program on your server and checks that Composer works. Composer is the tool that downloads
   Contao and its parts.

   {{% notice note %}}
By default, the Contao Manager uses the Composer Resolver Cloud. This is a service of the Contao Association that
does the heavy calculations for Composer, so that servers with little memory can install Contao too. Your package
information is sent to this service. You can change this with the button **Change**.
   {{% /notice %}}

   ![The system check]({{% asset "images/manual/installation/en/manager-system-check.png" %}}?classes=shadow)

   The line **Contao Installation** says "No Contao installation has been found." This is correct.
10. Click **Setup** in this line.
11. On the page **Welcome** click **Get started**.
12. The page **Webserver Setup** checks your folders. You should see "The directory structure on your web server is
    set up correctly!". Click **Continue**.

    ![Webserver setup]({{% asset "images/manual/installation/en/manager-webserver-setup.png" %}}?classes=shadow)

    {{% notice warning %}}
If you see an error here, your document root does not point to the folder `public`. Fix it in the admin panel of
your hosting provider.
    {{% /notice %}}

### Install Contao

13. On the page **Contao Installation** choose the version. If you are unsure, keep **Contao 6.0 (Latest)**. Choose
    **Contao 5.7 (Long Term Support)** if you want a version that is supported longer. If you want a ready-made example
    website to look at, tick **Install the Contao demo website**. Then click **Install**.

    ![Choose the Contao version]({{% asset "images/manual/installation/en/contao-manager-setup.png" %}}?classes=shadow)

    A **Background Task** starts. The Contao Manager downloads Contao. This takes a few minutes. You see the progress in
    the window. To see all details, click the console icon
    ![Show/Hide Console Output]({{% asset "icons/konsolenausgabe.png" %}}?classes=icon&lightbox=false).

    ![The installation is running]({{% asset "images/manual/installation/en/contao-manager-background-task.png" %}}?classes=shadow)

    {{% notice warning %}}
Do not close the browser while the background task is running.
    {{% /notice %}}

### Connect the database

14. The page **Database Connection** asks for the login data of your database. Fill in these fields:
    **Username**, **Password**, **Server (:Port)** and **Database Name**. Use the data you wrote down at the start.
    Alternatively, enter everything in one line in the field **Database URL**. Then click **Save**.

    ![The database connection]({{% asset "images/manual/installation/en/manager-database.png" %}}?classes=shadow)

    The Contao Manager saves the data in the file `.env.local` in your installation folder. You see "Successfully
    connected".
15. The Contao Manager now says "There are N pending schema updates". This means that the empty database still needs
    its tables. Click **Check database**.
16. You see the list of changes. Click **Execute**. When it is done, click **Confirm & Close**.

    ![The database changes]({{% asset "images/manual/installation/en/manager-database-updates.png" %}}?classes=shadow)

    ![The database is up to date]({{% asset "images/manual/installation/en/manager-database-done.png" %}}?classes=shadow)

### Create your back end account

{{% notice info %}}
This is the account you use to log in to the Contao back end, where you edit your website.
{{% /notice %}}

17. Fill in **Username**, **Name**, **E-mail address** and **Password**. Then click **Add account**.

    ![The back end account]({{% asset "images/manual/installation/en/manager-backend-account.png" %}}?classes=shadow)

### Done

18. You see "Congratulations! Contao x.y.z has been installed successfully." Click **Login to Contao**. This opens
    the Contao back end at `https://example.com/contao`. Log in with the account from step 17.

    ![Contao is installed]({{% asset "images/manual/installation/en/manager-installed.png" %}}?classes=shadow)

    To manage extensions and updates later, click **Launch Contao Manager** instead, or open
    `https://example.com/contao-manager.phar.php` again.

Next, you can [create the first start page](../../guides/add-first-index-page/).
