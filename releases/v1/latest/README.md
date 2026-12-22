# Network License Manager for MATLAB on Microsoft Azure

## Step 1: Launch the Template

Click the **Deploy to Azure** button below to deploy the cloud resources on Azure&reg;. This opens the Azure Portal in your web browser. You can deploy the resources in a new virtual network or in an existing virtual network.

<a href="https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fmathworks-ref-arch%2Flicense-manager-for-matlab-on-azure%2Fmaster%2Freleases%2Fv1%2Flatest%2Fazuredeploy.json" target="_blank"><img src="https://aka.ms/deploytoazurebutton"/></a></br></br>


> VM Platform: Windows Server 2025

> MATLAB&reg; Release: R2026b

## Step 2: Configure the Cloud Resources

Clicking the **Deploy to Azure** button opens the "Custom deployment" page in your browser. You can configure the parameters on this page. It is easier to complete the steps if you position these instructions and the Azure Portal window side by side. Create a new resource group by clicking **Create New**. Alternatively, you can select an existing resource group, but this can cause conflicts if resources are already deployed in it.

1. Specify and check the defaults for these resource parameters:

| Parameter label | Description |
| --------------- | ----------- |
| **Instance Type** | Azure instance type, see https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sizes. |
| **Client IP Address List** | A list of comma separated IP address ranges that can be used to access the license manager. These must be valid IP CIDR ranges of the form x.x.x.x/x. Use the value &lt;your_client_ip_address&gt;/32 to restrict access to only your computer. |
| **Admin Username** | Admin username, this is used to login to the Network License Manager for MATLAB dashboard. The username must start with a letter or underscore and contain only letters, digits, underscores (_), periods (.) and hyphens (-). |
| **Admin Password** | Admin password for the chosen username. This is used to login to the Network License Manager for MATLAB dashboard. |
| **Existing Vnet Resource ID** | Use this optional parameter to specify the Resource ID of an existing virtual network to deploy your server into. Specify this parameter only when you deploy using the Existing Virtual Network option. |
| **Existing Subnet Name** | Use this optional parameter to specify the name of an existing subnet within your virtual network to deploy your server into. Specify this parameter only when you deploy using the Existing Virtual Network option. |
| **Create Public IP Address** | Choose whether to create a public IP address for the Network License Manager VM. |
| **Image ID** | Optional Resource ID of a custom managed image in the target region. To use a prebuilt MathWorks image instead, leave this field empty. If you customize the build, for example by removing or modifying the included scripts, this can make the image incompatible with the provided ARM template. To ensure compatibility, modify the ARM template or image accordingly. |
| **Use Unique Server Name** | Choose whether to give the Network License Manager VM a hostname that is unique to this deployment. Select No to use the fixed hostname netlm-server. Select Yes to append a string derived from the resource group to the hostname, which avoids name resolution conflicts when you deploy multiple license manager VMs into the same virtual network. |


2. Tick the box to accept the Azure Marketplace terms and conditions.

3. Click the **Create** button.

## Step 3: Connect to the Dashboard

> **Note**: The Internet Explorer web browser is not supported for interacting with the dashboard.

1. In the Deployments for your resource group, select the Microsoft.Template deployment created in step 2 and select the **Outputs** section.
2. Copy the URL listed in the `NetworkLicenseManagerAddress` field. This is the HTTPS endpoint for the dashboard of the Network License Manager for MATLAB.

## Step 4: Sign in to the Dashboard
1. Paste the network license manager Address URL into a web browser.
2. Enter the username set at the time of the deployment along with the password for this user you created in Step 2.

    ![Console Login](../../../img/Console_Login.png)

> **Note**: The dashboard uses a self-signed certificate which can be changed. For information on changing the self-signed certificates, see [Change Self-signed Certificate](#change-self-signed-certificate).

## Step 5: Upload the License File
> **Note**: You will need the fixed network license manager Host ID to get a license file from the MathWorks&reg; License Center for your product. For more information, see the documentation for your product.

1. In the dashboard, go to **Administration > Manage License**.
2. Click **Browse**, select the license file you want to upload, and click **Open**.
3. Click **Upload License File**.

    ![Console Upload](../../../img/Console_Upload.png)

You are now ready to use the network license manager on Azure.

To configure your MATLAB products deployed in Azure to use the network license manager, see the product documentation. An example for MATLAB Parallel Server can be found at [MATLAB Parallel Server on Azure](https://github.com/mathworks-ref-arch/matlab-parallel-server-on-azure).

## Step 6: Connect Clients to the Network License Manager

To license MATLAB clients using the Network License Manager, ensure that the MATLAB clients are either in the same virtual network as the license manager VM, or in a [peered virtual network](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-connect-virtual-networks?tabs=portal). Before you deploy MATLAB clients, you must first deploy the Network License Manager and complete the previous steps in this guide.

You connect your clients to the license manager using the syntax `port@hostname` or `port@ip-address`, where:
- `port` is the server port the License Manager uses to listen for incoming requests (default: 27000).
- `hostname` is the computer name of the License Manager server.
- `ip-address` is the private IP address of the License Manager server.

If you are using [MathWorks Reference Architectures for Azure](https://github.com/topics/matlab-azure) to deploy MATLAB or MATLAB Parallel Server virtual machines, specify the License Manager address using the `MATLAB License Manager` parameter. For example: `27000@10.0.0.4` or `270000@licenseserver`.

Note: If you use `port@hostname` to license clients, ensure that the MATLAB Client VMs can resolve the `hostname` of the license server to its private IPv4 address. MathWorks recommends you use the `port@ip-address` syntax to license MATLAB clients to avoid name resolution failures.

### Example Architecture

The following diagram shows an example of architecture where the MATLAB client is in a peered network:

![Networking Architecture](../../../img/License_Manager_Networking_Architecture.png?raw=true)

In this example, the MATLAB client is configured to connect to the Network License Manager using the private IP address of the License Manager server.

# Additional Information

## Use Private IP Address
If your deployment does not require the Network License Manager VM to have a Public IPv4 address, set the `createPublicIPAddress` parameter to `No`. Specify the private IPv4 addresses of the clients that will access the VM or the License Manager dashboard in the `Client IP Address List` parameter.

## Update Network License Manager
To update the network license manager to a newer template, deploy the template into your existing resource group instead of deleting the resource group and creating a new one. The IP address of your Network License Manager VM stays the same, so you do not need to reconfigure MATLAB clients. The update replaces the VM, so you do need a new license file. Any changes made on the VM are not kept.

1. In the Azure Portal, on the **Resource groups** page, select your resource group. In the **Resources** tab, find the Network License Manager VM and its OS disk. In the **Type** column, they are listed as **Virtual machine** and **Disk**.
2. Delete the **Virtual machine** resource first, and then the **Disk** resource, because the disk cannot be deleted while the VM exists. To delete a resource, select its check box, select **Delete**, and confirm the deletion. For more information, see [Delete resource](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group#delete-resource) in the Azure documentation.
3. Select the **Deploy to Azure** button in [Step 1](#step-1-launch-the-template). On the "Custom deployment" page, select your existing resource group, enter the same parameter values as the original deployment (see [Step 2](#step-2-configure-the-cloud-resources)), and select **Create**.
4. When the deployment completes, follow [Step 3](#step-3-connect-to-the-dashboard) to [Step 5](#step-5-upload-the-license-file) to connect to the dashboard, sign in, and upload a new license file.

## Delete Your Cloud Resources
You can remove the Resource Group and all associated resources when you are done with them. Note that you cannot recover resources once they are deleted.
1. Sign in to the Azure Portal.
2. Select the Resource Group containing your resources.
3. Select the "Delete resource group" icon to destroy all resources deplyoyed in this group.
4. You will be prompted to enter the name of the resource group to confirm the deletion.

    ![Resource Group Delete](../../../img/Resource_Group_Delete.png)

## Change Self-signed Certificate
You can change the self-signed certificate used to connect to the dashboard. To upload an HTTPS certificate:
1. On the dashboard navigation menu, select **Administration** > **Manage HTTPS Certificate**.
1. Click **Browse** and select a certificate file. Only `.pfx` files are supported.
1. Enter the certificate password in the **Certificate Password** field.
1. Click **Upload Certificate**.

The server will automatically restart after uploading a certificate. You will need to sign out and sign back in.

## Troubleshooting
If your resource group fails to deploy, check the Deployments section of the Resource Group. It will indicate which resource deployments failed and allow you to navigate to the relevant error message.

----

Copyright 2021-2026 The MathWorks, Inc.

----