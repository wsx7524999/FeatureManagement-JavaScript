# Getting Started with Microsoft Feature Management for JavaScript

This guide will help you set up your account and get started with using feature flags in your JavaScript applications.

## Table of Contents

- [What is Feature Management?](#what-is-feature-management)
- [Account Setup Options](#account-setup-options)
  - [Option 1: Azure App Configuration (Recommended)](#option-1-azure-app-configuration-recommended)
  - [Option 2: Local Configuration Files](#option-2-local-configuration-files)
- [Quick Start](#quick-start)
- [Basic Usage Examples](#basic-usage-examples)
- [Next Steps](#next-steps)

## What is Feature Management?

Feature management provides a way to develop and expose application functionality based on features. It allows you to:

- **Enable/disable features** without redeploying code
- **Target specific users or groups** with feature rollouts
- **Run A/B tests** and experiments
- **Gradually roll out features** to minimize risk
- **Manage feature lifecycles** across environments

## Account Setup Options

You have two main options for managing feature flags:

1. **Azure App Configuration** - Cloud-based service (recommended for production)
2. **Local Configuration Files** - JSON files in your project (good for development/testing)

### Option 1: Azure App Configuration (Recommended)

Azure App Configuration provides a centralized service to manage application settings and feature flags with built-in security, high availability, and easy integration.

#### Prerequisites

- An Azure account - [Create one for free](https://azure.microsoft.com/free/)
- Azure CLI (optional) - [Install instructions](https://docs.microsoft.com/cli/azure/install-azure-cli)

#### Step 1: Create an Azure Account

1. Visit [Azure Portal](https://portal.azure.com)
2. Sign up for a free account if you don't have one
3. Complete the registration process

#### Step 2: Create an Azure App Configuration Store

**Using Azure Portal:**

1. Sign in to the [Azure Portal](https://portal.azure.com)
2. Click **Create a resource**
3. Search for **App Configuration**
4. Click **Create**
5. Fill in the required fields:
   - **Subscription**: Select your subscription
   - **Resource group**: Create new or select existing
   - **Resource name**: Choose a unique name (e.g., `my-app-config`)
   - **Location**: Select a region near you
   - **Pricing tier**: Select **Free** for getting started
6. Click **Review + create**, then **Create**
7. Wait for deployment to complete

**Using Azure CLI:**

```bash
# Login to Azure
az login

# Create a resource group (if you don't have one)
az group create --name myResourceGroup --location eastus

# Create an App Configuration store
az appconfig create --name myAppConfigStore --resource-group myResourceGroup --location eastus --sku Free
```

#### Step 3: Get Your Connection String

**Using Azure Portal:**

1. Navigate to your App Configuration resource
2. Click **Access keys** in the left menu
3. Copy the **Connection string** (Primary or Secondary)

**Using Azure CLI:**

```bash
az appconfig credential list --name myAppConfigStore --resource-group myResourceGroup
```

⚠️ **Important**: Keep your connection string secure! Never commit it to source control.

#### Step 4: Create Your First Feature Flag

**Using Azure Portal:**

1. In your App Configuration resource, click **Feature manager** in the left menu
2. Click **+ Create**
3. Enter a feature flag key (e.g., `Beta`)
4. Optionally add a description
5. Toggle **Enable feature flag** to ON
6. Click **Apply**

**Using Azure CLI:**

```bash
az appconfig feature set --name myAppConfigStore --feature Beta --label production
```

#### Step 5: Use in Your Application

```javascript
import { load } from "@azure/app-configuration-provider";
import { FeatureManager, ConfigurationMapFeatureFlagProvider } from "@microsoft/feature-management";

// Load feature flags from Azure App Configuration
const connectionString = process.env.AZURE_APP_CONFIG_CONNECTION_STRING;
const appConfig = await load(connectionString, {
    featureFlagOptions: {
        enabled: true,
        selectors: [{
            keyFilter: "*"
        }]
    }
});

// Create feature manager
const featureProvider = new ConfigurationMapFeatureFlagProvider(appConfig);
const featureManager = new FeatureManager(featureProvider);

// Check if a feature is enabled
const isBetaEnabled = await featureManager.isEnabled("Beta");
console.log("Beta feature is:", isBetaEnabled ? "enabled" : "disabled");
```

#### Best Practices for Azure App Configuration

1. **Use environment variables** for connection strings
2. **Use separate stores** for different environments (dev, staging, production)
3. **Enable managed identity** for production deployments
4. **Use labels** to organize feature flags by environment
5. **Set up backup and disaster recovery** for critical configurations

### Option 2: Local Configuration Files

For development and testing, you can use local JSON files to define feature flags.

#### Step 1: Create a Configuration File

Create a file named `feature-flags.json` in your project:

```json
{
    "feature_management": {
        "feature_flags": [
            {
                "id": "Beta",
                "description": "Beta features for early access",
                "enabled": true,
                "conditions": {
                    "client_filters": []
                }
            },
            {
                "id": "Premium",
                "description": "Premium user features",
                "enabled": false,
                "conditions": {
                    "client_filters": []
                }
            }
        ]
    }
}
```

#### Step 2: Load Configuration in Your Application

```javascript
import { promises as fs } from "fs";
import { FeatureManager, ConfigurationObjectFeatureFlagProvider } from "@microsoft/feature-management";

// Load feature flags from JSON file
const configFile = await fs.readFile("./feature-flags.json", "utf-8");
const config = JSON.parse(configFile);

// Create feature manager
const featureProvider = new ConfigurationObjectFeatureFlagProvider(config);
const featureManager = new FeatureManager(featureProvider);

// Check if a feature is enabled
const isBetaEnabled = await featureManager.isEnabled("Beta");
console.log("Beta feature is:", isBetaEnabled ? "enabled" : "disabled");
```

## Quick Start

### Installation

Install the required package:

```bash
npm install @microsoft/feature-management
```

For Azure App Configuration integration:

```bash
npm install @microsoft/feature-management @azure/app-configuration-provider
```

### Simple Example

```javascript
import { FeatureManager, ConfigurationObjectFeatureFlagProvider } from "@microsoft/feature-management";

// Define feature flags
const config = {
    feature_management: {
        feature_flags: [
            {
                id: "WelcomeMessage",
                enabled: true,
                conditions: { client_filters: [] }
            }
        ]
    }
};

// Create feature manager
const featureProvider = new ConfigurationObjectFeatureFlagProvider(config);
const featureManager = new FeatureManager(featureProvider);

// Use feature flags in your code
if (await featureManager.isEnabled("WelcomeMessage")) {
    console.log("Welcome to our application!");
}
```

## Basic Usage Examples

### Example 1: Simple On/Off Toggle

```javascript
// Check if a feature is enabled
const isNewUIEnabled = await featureManager.isEnabled("NewUI");

if (isNewUIEnabled) {
    // Show new UI
    renderNewUI();
} else {
    // Show old UI
    renderOldUI();
}
```

### Example 2: Feature with Targeting

Feature flags can target specific users or groups:

```json
{
    "id": "PremiumFeatures",
    "enabled": true,
    "conditions": {
        "client_filters": [
            {
                "name": "Microsoft.Targeting",
                "parameters": {
                    "Audience": {
                        "Users": ["user1@example.com", "user2@example.com"],
                        "Groups": ["PremiumUsers"],
                        "DefaultRolloutPercentage": 20
                    }
                }
            }
        ]
    }
}
```

```javascript
import { TargetingContext } from "@microsoft/feature-management";

// Define targeting context accessor
const targetingContextAccessor = {
    getTargetingContext: () => {
        return new TargetingContext("user1@example.com", ["PremiumUsers"]);
    }
};

// Create feature manager with targeting
const featureManager = new FeatureManager(featureProvider, {
    targetingContextAccessor
});

// Feature will only be enabled for targeted users
const hasPremiumAccess = await featureManager.isEnabled("PremiumFeatures");
```

### Example 3: Percentage Rollout

```json
{
    "id": "NewCheckout",
    "enabled": true,
    "conditions": {
        "client_filters": [
            {
                "name": "Microsoft.Targeting",
                "parameters": {
                    "Audience": {
                        "DefaultRolloutPercentage": 25
                    }
                }
            }
        ]
    }
}
```

This configuration enables the feature for 25% of users randomly.

### Example 4: Time Window Filter

```json
{
    "id": "HolidaySale",
    "enabled": true,
    "conditions": {
        "client_filters": [
            {
                "name": "Microsoft.TimeWindow",
                "parameters": {
                    "Start": "2024-12-01T00:00:00Z",
                    "End": "2024-12-31T23:59:59Z"
                }
            }
        ]
    }
}
```

## Next Steps

Now that you have your account set up and understand the basics:

1. **Explore Examples**: Check out the [examples](./examples/) folder for complete working applications:
   - [Console App](./examples/console-app/) - Basic feature flag usage
   - [Express App](./examples/express-app/) - Feature flags in a web application
   - [Quote of the Day](./examples/quote-of-the-day/) - Advanced usage with telemetry and variants

2. **Read the Documentation**:
   - [Feature Management Overview](https://learn.microsoft.com/azure/azure-app-configuration/feature-management-overview)
   - [Feature Management JavaScript Reference](https://learn.microsoft.com/azure/azure-app-configuration/feature-management-javascript-reference)
   - [Azure App Configuration Quickstart](https://learn.microsoft.com/azure/azure-app-configuration/quickstart-feature-flag-javascript)

3. **Advanced Topics**:
   - Custom feature filters
   - Variant feature flags for A/B testing
   - Integration with Application Insights for telemetry
   - Using managed identity for secure access

4. **Join the Community**:
   - Report issues or request features on [GitHub](https://github.com/wsx7524999/FeatureManagement-JavaScript/issues)
   - Read the [Contributing Guide](./CONTRIBUTING.md) to contribute to the project

## Troubleshooting

### Common Issues

**Issue**: Connection string authentication fails
- **Solution**: Verify your connection string is correct and not expired
- **Solution**: Check that your App Configuration store is in the correct subscription

**Issue**: Feature flag not found
- **Solution**: Verify the feature flag name matches exactly (case-sensitive)
- **Solution**: Check that feature flags are properly configured in Azure App Configuration

**Issue**: Targeting not working as expected
- **Solution**: Ensure `targetingContextAccessor` is properly configured
- **Solution**: Verify targeting context includes correct user ID and groups

## Support

For additional help:

- Check the [Support](./SUPPORT.md) document
- Review [Security](./SECURITY.md) guidelines
- Visit the [Azure App Configuration documentation](https://learn.microsoft.com/azure/azure-app-configuration/)

## Additional Resources

- [Microsoft Feature Management Documentation](https://learn.microsoft.com/azure/azure-app-configuration/concept-feature-management)
- [Azure App Configuration Pricing](https://azure.microsoft.com/pricing/details/app-configuration/)
- [Feature Flag Best Practices](https://learn.microsoft.com/azure/azure-app-configuration/howto-best-practices)
