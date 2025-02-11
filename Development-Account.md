## 🍠 **Development Account Tutorial** 🍠

This guide walks you through the essential steps to access and configure your Azure Development Account and services. You’ll learn how to set up environment variables in your project for seamless integration with Azure services like Cosmos DB. 🥔✨

---

### 🔑 **Step 1: Log in to Your Azure Account**
To start, you’ll need to sign in to your Azure account.

1. Open [[Azure Portal](https://portal.azure.com/)](https://portal.azure.com/).
2. Enter your credentials and log in.
3. Once logged in, you'll have access to your Azure resources and services.

---

### 🛠 **Step 2: Access More Services**
Azure offers a variety of services to help you manage your application. To explore and manage these services:

1. Click on **All services** in the left sidebar.
2. Browse through the available Azure services like App Services, Databases, Virtual Machines, and more. 

---

### 🏷 **Step 3: Go to Resource Groups**
Resource Groups in Azure help you organize and manage your resources.

1. In the **All services** tab, search for **Resource Groups**.
2. Click on **Resource groups** from the list of services.
3. Select your desired resource group. If you haven’t created one yet, you can create a new resource group here.

---

### 🔍 **Step 4: Locate Your Application Service**
Find the Azure App Service where your application is deployed.

1. Inside your selected Resource Group, search for your **Application Service**.
2. This could be an App Service, Function App, or any other relevant service that hosts your app.
3. Click on the **App Service name** to view its details.

---

### ⚙️ **Step 5: Configure Application Settings**
Now it’s time to configure your application’s settings, including environment variables.

1. In your App Service’s dashboard, navigate to **Configuration** under the **Settings** section.
2. Use the **Application settings** tab to manage the environment variables.
3. Search for `IOTRMS_COSMOS_ACCOUNT` and `IOTRMS_COSMOS_KEY`.
4. Make sure to note the values, as you’ll need them to configure your local development environment.

---

### 🔐 **Step 6: Set Environment Variables in `launchSettings.json`**
To connect your application to Azure Cosmos DB (or any other services), you need to add the environment variables to your local project configuration. This is done in the `launchSettings.json` file in your project.

1. Open the `launchSettings.json` file located in the **Properties** folder of your project.
2. Under the `profiles` section, find the profile related to your application. For example, the `IotRmsWeb` profile.
3. Add the `IOTRMS_COSMOS_ACCOUNT` and `IOTRMS_COSMOS_KEY` environment variables to the `"environmentVariables"` section.

Here’s an example of how your `launchSettings.json` should look:

```json
{
  "profiles": {
    ...
    "IotRmsWeb": {
      ...
      "environmentVariables": {
        "IOTRMS_COSMOS_ACCOUNT": "https://<your-cosmos-db-account>.documents.azure.com:443/",
        "IOTRMS_COSMOS_KEY": "ofjwaofjaopgoaenvpovea...",
        ...
      }
    }
  }
}
```

4. Save the file after making changes.

---

### 🚀 **Step 7: Verify the Configuration**
Once your environment variables are set:

1. Run your application locally or in the development environment.
2. Ensure that your application can successfully connect to Azure Cosmos DB (or any relevant service).
3. Test the application to verify the connection and make sure everything works as expected.

---

### 🌟 **Wrap Up**
With these steps, you’ve successfully set up your Azure Development Account and configured your application to work with Azure services like Cosmos DB. Now you can deploy your application and manage your Azure resources seamlessly!

---

### 💡 **Pro Tip:**
For better security, consider storing sensitive values like `IOTRMS_COSMOS_KEY` in Azure Key Vault rather than hardcoding them in `launchSettings.json` or environment variables. This ensures that your secrets are securely managed.

---

**Happy coding, and enjoy your Azure experience!** 💻🥔

