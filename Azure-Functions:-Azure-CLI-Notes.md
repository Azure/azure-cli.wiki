Following are some known issues that we are tracking to resolve for Azure Functions using CLI.

Known Issues & Notes:
* When using `az function app create`, customers are not able to create apps with the Consumption plan. This applies to creating a new plan, as well as attempting to leverage existing an existing plan. As a workaround, we recommend leveraging Azure Portal or Core Tools to create new Function apps.
* If attempting to use the `az function app create` command with an existing Consumption plan, the existing plan will not be used, and a new one will be created instead.

We are currently investigating and working on resolving these issues. In the meantime, we recommend using [Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local?tabs=windows%2Cisolated-process%2Cnode-v4%2Cpython-v2%2Chttp-trigger%2Ccontainer-apps&pivots=programming-language-python) or [Portal](https://learn.microsoft.com/en-us/azure/azure-portal/) for creating new Function Apps if using a Consumption plan.

For any questions, please create an [issue](https://github.com/Azure/azure-cli/issues).