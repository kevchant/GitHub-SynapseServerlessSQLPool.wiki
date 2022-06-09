One thing that is important to realize when working with workflows is that you need to avoid putting sensitive information about Azure Synapse inside your workflows. 

A good example of how somebody can accidentally expose sensitive information can be found in my post '[Keep your Azure Synapse secrets secret in GitHub](https://www.kevinrchant.com/2022/05/18/keep-your-azure-synapse-secrets-secret-in-github/)'.

In reality, there are a various ways you can keep sensitive information secure when working with workflows within GitHub. Including the below methods:

1. Adding [encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets?WT.mc_id=DP-MVP-5004032) to your repository.
2. Adding [encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets?WT.mc_id=DP-MVP-5004032) at an organization level (depending on which GitHub product you are using)
3. Using a GitHub Action called [get-keyvault-secrets](https://github.com/Azure/get-keyvault-secrets/actions/?WT.mc_id=DP-MVP-5004032) to get secrets from the [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts?WT.mc_id=DP-MVP-5004032) service.

Due to more companies requesting the use of Azure Key Vault options 3 may be more appealing to you.