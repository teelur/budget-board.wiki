SimpleFIN Bridge is a service that will automatically sync your bank account data to your deployed Budget Board app.

- You will need to link your bank accounts to SimpleFIN and generate an API token for Budget Board.

## Creating an API Token

1. Follow the instructions at [SimpleFIN Bridge](https://beta-bridge.simplefin.org/) to create an account. This service requires a subscription for a modest monthly or yearly fee.
2. After creating an account, you will be able to link your financial institutions on the `My Account` page by clicking the `New Connection` button under `Financial Institutions`.
3. Once you have linked your accounts, go to the `Apps` section and click on the `New Connection` button to generate an API Key. Choose a name for the token to make it easier to identify in the future (i.e. BudgetBoardToken).
4. Copy the provided API key and save it for later. You will only see that code once!

## Adding the SimpleFIN Token to your Budget Board Account

1. Log into Budget Board.
2. Click on your account bubble at the bottom of the sidebar and click on the `Account` menu item to navigate to the `Account Settings` page.
3. Click on the `Link your SimpleFin account.` button and enter the API key you copied earlier. Be sure to not include any leading/trailing spaces!
4. Click on `Save Changes` and you should get a confirmation that your API key was valid.

SimpleFIN should update your data every 24 hours. Budget Board will automatically poll this data every 8 hours and record any changes, but you can manually sync using the `Sync` button in the top right of the header.

- You may periodically need to re-enter your financial institution credentials on SimpleFIN.
  - If you notice your account's `Last Updated` field is several days out of date, or you get an error when manually syncing, you may need to check your account's status in SimpleFIN.
  - This can be done from the `My Account` page on SimpleFIN by clicking the `Adjust` button. You will likely be prompted to re-enter your credentials to re-authenticate.
