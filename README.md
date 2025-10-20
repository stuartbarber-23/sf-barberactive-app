# BarberActive Salesforce App
This repository is for the BarberActive Salesforce instance for tracking fitness activities

## File structure
All files are in their package directories in `force-app/main/` folder. By default, any new metadata will be retrieved into `force-app/main/unsorted/` and must be moved to the correct package directory. If there are any files in `force-app/main/unsorted/` (except `.gitkeep`), the pipeline will fail. As we no longer use `force-app/main/default`, the pipeline will fail if any files are left in that directory.

`force-app/main/core` has any files which should be available regardless of package, department, project, etc. Also files which are required by more than one package, e.g. `Sales` app is used by both Marketing and Sales.

IF YOU SEE FILES IN THE WRONG PACKAGE DIRECTORY, PLEASE MOVE THEM TO THE CORRECT ONES - LET'S CLEAN AS WE GO.

## Development cycle
- TODO: branch naming here or confluence?
    - Create a dev branch from `main` for your ticket
    - prefix it with `feature`, `bugfix` or `hotfix`, followed by a `slash`, then `ticket number and a description of changes in your branch in kebab case` - this will group branches by visual "folders" in git
    - Example branch name: `bugfix/ZIIP-123-fix-layer-8-error`
- TODO: development cycle with INIT manifest and "local" branch?
- Create a development scratch org by running `scripts/create-scratch.sh` in your terminal
    - ALWAYS MAKE SURE DevHub IS CORRECT, IT WILL BE DISPLAYED AT THE BEGINNING OF THE SCRIPT
    - You can pass additional arguments:
        - -h - y/n - use default dev hub yes or no
        - -o - y/n - open scratch org when finished yes or no
        - -d - X - number of days to keep the scratch org for, will default to 7 if left blank
        - -c - y/n - 'y' to create a new scratch org, 'no' to reuse existing (based on alias)
        - -u - your_email@example.com - email to set the scratch org user with
        - -n - XYZ - scratch org name
    - You can pass all arguments when running the command and avoid any prompts, update your email and ticket number:
        ```
        scripts/bash/create-scratch.sh -h y -o y -d 7 -c y -u YOUR.EMAIL@ziipline.com -n TICKET_NUMBER
        ```
- Make changes on your development scratch org, retrieve changes with `sf project retrieve start -c`, commit and push your changes into your dev branch
- When done with development, test new functionality and run all tests on your dev scratch org. Make sure all pass
- Always merge `main` into your branch and resolve any conflicts before opening a `Pull Request`!
- Open a `Pull Request` into `main`
    - The title should start with your ticket number followed by a brief description of all changes, e.g. `ZIIP-123 fix layer 8 error`
- Wait until all automated checks completed successfully (the `Pipeline` on your PR)
    - Always check the "Check coding standards" step! Did your changes add any violations? Fix them before continuing!
- After all automated checks passed successfully
- Reach out to a colleague for a code review
- If the code review was not successful, ticket will go back to be worked on
    - Close the PR
- After a successful code review, arrange a call with QAs for testing
    - Do any manual pre-deployment steps on `staging`
- `Approximately 10 minutes before the QA call`, manually start `staging` deployment by following these steps:
    - On the website of your PR in BitBucket, click the name of your branch
    - A pop-up will show - click on the link to your branch
    - In the bottom-right, in the `Pipelines` drop-down section, click `Run Pipeline`
    - Select `custom: deploy-to-staging` and click `Run`
    - Monitor `staging` deployment to confirm it was successful
        - If the validation in staging or production is `Skipped` but you made changes inside the `force-app` folder, make a whitespace change in any file inside `force-app` folder and push again
- If QA or UAT were not successful, the ticket will go back to be worked on
    - Manually run the `custom: revert-after-defect` pipeline for your branch!
    - Close the PR
- When QAs are happy with the changes:
    - QAs need to additionally approve the PR to allow merging
    - Click `Merge` on the PR
    - Make sure `Squash` merge strategy is selected
    - Make sure `Close source branch` is checked
- Monitor `prod` deployment in `BitBucket Pipelines` to confirm it was successful


# Manual steps

## Customer Success Portal - Scratch org Pre-deployment Steps (LWR)
- *Follow steps below on any new scratch org if you need to work on the Customer Success Portal*
- In `.forceignore`, uncomment `ZL Customer Success Portal User.profile-meta.xml` line, leave the leading exclamation mark to exclude that profile from earlier ignore
- In `.forceignore`, remove all lines in `LWR Customer Success site - needs manual pre-deployment steps, see README` section
- Open the details page of the user who will deploy the Customer Success Portal, assign the `ZL Customer Success Manager PSG` permission set group to them
- Create a new site - go to `Setup -> Digital Experiences -> All Sites -> New`
    - Choose `Build Your Own (LWR)` template, click `Get Started`
    - Name: `Customer Success`
    - URL: `customersuccess`
    - Click `Create`
- On the page of the site, click the `Administration` tile, then `Members` in the menu on the left. In `Available Permission Sets` add the `CICD` permission set and click `Save`
- Deploy site files and profiles by running 
    ```
    sf project deploy start --wait 120 --ignore-conflicts --ignore-warnings --verbose --source-dir force-app/main/customer-success/digitalExperiences/site/Customer_Success1/ --source-dir "force-app/main/customer-success/profiles/ZL Customer Success Portal User.profile-meta.xml"
    ```
- Proceed with Post-deployment steps below

## Customer Success Portal Post-deployment Steps (LWR)
- *Follow below below on any new scratch org and on STAGING or PROD after deploying changes to the Portal*
- Go to `Setup -> Digital Experiences -> All Sites`,  -> click `Workspaces` next to Customer Success
- Click `Administration` and, in `Settings`, validate that the Status is `Active`. If not, click the `Activate` button
- Go to `Setup -> Digital Experiences -> All Sites`,  -> click `Builder` next to Customer Success
- Click `Publish` in the top right of the screen

## Google reCAPTCHA and Password Reset (LWR) (staging and prod)

- Any domain accessing the site and requiring the use of reset password functionality (e.g. production) will need to be added to the google admin console here: https://www.google.com/recaptcha/admin/site/735899922. 
- Note the Site Key (client) & Secret Key (server)
- In Builder `Setup -> Digital Experiences -> All Sites -> Workspaces (for Customer Success) -> Administration -> Login and Registration` scroll down to the 'Headless Forgot Password' section
- Enable 'Allow password reset via the Headless Forgot Password API' and 'Require reCAPTCHA to access this API'
- Set Max OTP attempts (default is 5).
- In Builder `Setup -> Digital Experiences -> All Sites -> Builder (for Customer Success) -> Settings`
- Add 'https://www.google.com' and 'https://www.gstatic.com' in the Trusted Sites for Scripts section
- In Builder again, `Setup -> Digital Experiences -> All Sites -> Builder (for Customer Success) -> Pages` open the 'Login' folder and click into the 'Forgot Password' page 
- Click the 'Forgot Password Page Container' LWC and a settings menu will pop up on the right hand site
- Enter the reCAPTCHA Site Key noted down earlier from the google admin console 
- Click `Publish` in the top right of the screen

## Marketing - Post-Deployment Steps
- Set Up Salesforce Foundations
    - Ensure the Admin User has the following:
        - Data Cloud Architect Permission Set
        - All Starter Apps Licence 
    - Follow Set Up Guides on 'Salesforce Foundations' & 'Data Cloud Set Up Home' pages in Setup
    - Configure Marketing SetUp from the following guide: https://help.salesforce.com/s/articleView?id=xcloud.base_setup_data_cloud.htm&type=5 

- Add Marketing Users to Content Workspace - Complete as a System Admin
    - Add Marketing Users as Contributer's to the 'Content Workspace' Content Workspace 
    - Grant the selected Users either 'Content Manager' or 'Content Admin' roles

In Target Org:
- Go to setup, pipeline user, then enable manage sharing in system permissions for the user.
    - Flows permissions to enable via PS or profile: create or edit flows, manage flows, view flows, disable flows.


# Pipeline info

## Commention specific sections of XML files - Scratch-org Comments
Some sections of specific files are not deployable to a new scratch org without pre-deployment manual steps. To unblock deploying to a new scratch org, sections of XML can be commented out with `<!--SCRATCH-ORG-COMMENT-START-` and `-SCRATCH-ORG-COMMENT-END-->`. Anything between those tags will be ignored when deploying to a scratch org to unblock deployments. The pipeline will remove those tags to deploy to staging and prod.

## Using JWT keys in BitBucket pipelines
BitBucket doesn't allow multiline variables, that makes it impossible to store a JWT key in its original format as an encrypted variable.
To work around it:
- Replace new lines in the original key file with the pipe `|` character. If I have a `staging.key` file I would run:
    ```
    tr '\n' '|' < staging.key > staging-inline.key
    cat staging-inline.key
    ```
- Snippet above will display the new one-line value - copy it into an encrypted ("secret" or "secure") variable, in this example it's called `SF_STAGING_JWT_KEY`
- In the pipeline, revert the pipe character `|` into new lines and save the key as a temp file in pipeline's container (we delete and recreate the temporary `keys` directory first just in case):
    ```
    rm -rf ./keys && mkdir ./keys && echo "$SF_STAGING_JWT_KEY" | tr '|' '\n' > ./keys/server.key
    ```
- Now we have a valid JWT key in a temporary `./keys/server.key` file which we can use in the pipeline

# Ziipline Sales (OG Grad Project 2025)

## Pre Deployment Steps:
- Through Setup, Enable Opportunity Product setting.
- Through Setup, Enable Reveunue Scheduling for 'All' products
- Through Setup, Enable Forecasting
- Activate all Slack flows
- Slack Set up
    - Enable Slack in Target Org (don through Setup)
    - Connect Target Org to Target Workspace (Through Guide on Setup)

## Post Deployment Steps:
-  Share 'Sales Dashboards Reports' folder and 'Sales Dashboards' Folder by enabling sharing with Ziipline Commercial Team public group
- Add the ZiiplineCommercialTeam permission set group to the users who need it 
- Create the Slack channel for the Ziipline Comercial Team in Slack instance. 
- Update Reporting and Notifications sending flows so that the Slack Message variable values to show Ziipline Slack values, and is connected to the channel created in the previous step
- Setting up Einstein Activity Capture manually 
    - Enabling it in the target org
    - Check if this is included in Sales Permission Set Group
    - Manually connecting required users emails with Salesforce
    - Connect each user separately for Einstein 
    - For this go to users personal settings
    - Go to connected apps
    - Go to Email and calendar accounts
    - Click on New Account and connect your Google account
    - Follow the next steps on the page

- Check all permission sets and licences assignments accordingly (for sales)
- Check all flows are activated (for sales)
- Check if OWD is public, no need to set FLS
- FlexiPage assignments - check if they are assigned to the ZL Sales app for 'Standard User' and 'Sys Admin' profiles
- Create Price Book record entries
    - Customer Success
    - Project

