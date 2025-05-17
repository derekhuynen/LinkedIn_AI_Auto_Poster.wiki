# LinkedIn Auto Poster

## Overview

The LinkedIn Auto Poster is an automated solution designed to streamline the process of creating and posting content on LinkedIn. This project leverages Azure services to generate engaging posts, publish them on LinkedIn, and store them for future use. It is designed to save time and ensure consistent, high-quality content delivery.

## Features

- **Daily Automation**: Automatically runs once a day at 9 AM to handle the entire posting process.
- **Dynamic Topic Generation**: Uses Azure OpenAI to generate unique topics based on recent posts, avoiding repetition.
- **Content Creation**: Generates engaging LinkedIn posts using Azure OpenAI.
- **LinkedIn Integration**: Publishes posts directly to LinkedIn.
- **Data Storage**: Saves posts to Azure Cosmos DB for future reference and analytics.

## Architecture

The project is built using the following components:

- **Azure Functions**: Timer-triggered function to execute the daily automation.
- **Azure OpenAI**: For generating topics and LinkedIn posts.
- **Azure Cosmos DB**: For storing posts and ensuring data persistence.
- **Environment Variables**: Securely manages sensitive information like API keys and connection strings.

## Workflow

The LinkedIn Auto Poster follows this workflow:

1. **Fetch Recent Posts**: Retrieves the last 3 posts from Azure Cosmos DB.
2. **Generate Topic**: Uses the `generate_topic_derek_huynen` prompt with Azure OpenAI to create a new topic, ensuring no repetition.
3. **Generate LinkedIn Post**: Calls Azure OpenAI with the `generate_linkedin_post_derek_huynen` prompt to generate a LinkedIn post based on the topic.
4. **Publish Post**: Posts the generated content to LinkedIn using the LinkedIn API.
5. **Save Post**: Stores the published post in Azure Cosmos DB for future reference.

## Environment Variables

The following environment variables are required for the application:

- `AzureWebJobsStorage`: UseDevelopmentStorage=true (for local development).
- `FUNCTIONS_WORKER_RUNTIME`: Specifies the runtime (e.g., `node`).
- `OPENAI_API_KEY`: API key for Azure OpenAI.
- `OPENAI_ENDPOINT`: Endpoint for Azure OpenAI.
- `OPENAI_API_VERSION`: API version for Azure OpenAI.
- `LINKEDIN_ACCESS_TOKEN`: Access token for LinkedIn API.
- `LINKEDIN_MEMBER_URN`: LinkedIn member URN for posting.
- `COSMOS_KEY`: Key for Azure Cosmos DB.
- `COSMOS_ENDPOINT`: Endpoint for Azure Cosmos DB.
- `COSMOS_DATABASE_ID`: Database ID for Azure Cosmos DB.
- `COSMOS_LINKEDIN_CONTAINER`: Container name for storing LinkedIn posts.
- `ENABLED_TESTING`: Flag to enable testing mode.

## Project Structure

```
linkedin_auto_poster/
├── host.json
├── local.settings.json
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts
│   ├── constants/
│   ├── flow/
│   │   └── linkedin_post_flow.ts
│   ├── functions/
│   │   ├── auto_post.ts
│   │   └── test_linkedin_post.ts
│   ├── prompts/
│   │   ├── generate_linkedin_post_derek_huynen.md
│   │   └── generate_topic_derek_huynen.md
│   ├── service/
│   │   ├── CosmosService.ts
│   │   ├── LinkedinService.ts
│   │   ├── MdService.ts
│   │   └── OpenAiService.ts
│   └── types/
│       └── Post.ts
├── scripts/
│   ├── deploy-infra.sh
│   └── publishProfile.publishsettings
├── ReadMe.md
```

### Key Files

- **`linkedin_post_flow.ts`**: Orchestrates the workflow for generating and posting LinkedIn content.
- **`auto_post.ts`**: Contains the Azure Function logic for the timer trigger.
- **`CosmosService.ts`**: Handles interactions with Azure Cosmos DB.
- **`LinkedinService.ts`**: Manages LinkedIn API integration.
- **`OpenAiService.ts`**: Interfaces with Azure OpenAI for content generation.

## Setup Instructions

### General Setup

1. **Clone the Repository**:

   ```bash
   git clone <repository-url>
   cd linkedin_auto_poster
   ```

2. **Install Dependencies**:

   ```bash
   cd linkedin_auto_poster
   npm install
   ```

3. **Configure Environment Variables**:
   Update the `local.settings.json` file with the required environment variables.

4. **Run Locally**:
   Use the Azure Functions Core Tools to start the function locally:

   ```bash
   func start
   ```

5. **Deploy to Azure**:
   Deploy the function to Azure using the Azure Functions Core Tools:

   ```bash
   func azure functionapp publish <function-app-name>
   ```

### Setting Up Azure AI

1. **Azure AI Foundry**:

   - Navigate to the Azure portal and create an Azure AI Foundry resource.
   - Configure the resource with the required settings for your project.

2. **Azure AI Hub**:

   - Create an Azure AI Hub resource to manage your AI models.
   - Link the AI Foundry resource to the AI Hub.

3. **AI Model**:
   - Deploy the required AI model (e.g., OpenAI GPT) in the Azure AI Hub.
   - Note the endpoint and API key for the deployed model.

### Setting Up LinkedIn Integration

1. **Create a LinkedIn Developer Project**:

   - Visit [LinkedIn Developers](https://www.linkedin.com/developers).
   - Create a new project for your default company page or as an individual developer.

2. **Add Products**:

   - Add the required products (e.g., Sign In with LinkedIn, Share on LinkedIn) to your project.

3. **Generate Access Token**:

   - Use the [LinkedIn OAuth Token Generator](https://www.linkedin.com/developers/tools/oauth/token-generator) to generate an access token.

4. **Retrieve URN Number**:

   - Use Postman or a similar tool to call the following API:
     ```
     GET https://api.linkedin.com/v2/userinfo
     Authorization: Bearer <ACCESS_TOKEN>
     ```
   - Extract the `sub` field from the response, which is your LinkedIn URN number.

5. **Save Credentials**:
   - Save the access token and URN number in the `local.settings.json` file under `LINKEDIN_ACCESS_TOKEN` and `LINKEDIN_MEMBER_URN`.

### Setting Up Cosmos DB

1. **Create a Cosmos DB Resource**:

   - Navigate to the Azure portal and create a Cosmos DB resource.

2. **Create a Container**:

   - Inside the Cosmos DB resource, create a container for storing LinkedIn posts.

3. **Define the Data Model**:

   - Use the data model defined in `src/types/Post.ts` for the container schema.

4. **Save Credentials**:
   - Save the Cosmos DB endpoint and key in the `local.settings.json` file under `COSMOS_ENDPOINT` and `COSMOS_KEY`.

## Best Practices

- **Security**: Use Azure Key Vault to manage sensitive information like API keys and connection strings.
- **Error Handling**: Implement retry logic with exponential backoff for transient errors.
- **Performance**: Optimize database queries and use caching where applicable.
- **Logging**: Enable detailed logging for monitoring and debugging.

## Future Enhancements

- Add support for multiple social media platforms.
- Implement a web interface for managing topics and viewing post history.
- Integrate analytics to track post performance.

## References

- [Azure Functions Documentation](https://learn.microsoft.com/en-us/azure/azure-functions/)
- [Azure OpenAI Documentation](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/)
- [Azure Cosmos DB Documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/)
