---
title: Docker Build Installation & Configuration
meta_desc: Provides an overview on how to configure the Pulumi Docker Build Provider.
layout: package
---

The Pulumi Docker Build provider builds modern Docker images with [buildx](https://docs.docker.com/reference/cli/docker/buildx/) and [BuildKit](https://docs.docker.com/build/buildkit/).

## Installation

The Docker Build provider is available as a package in all Pulumi languages:

* JavaScript/TypeScript: [`@pulumi/docker-build`](https://www.npmjs.com/package/@pulumi/docker-build)
* Python: [`pulumi-docker-build`](https://pypi.org/project/pulumi-docker-build/)
* Go: [`github.com/pulumi/pulumi-docker-build/sdk/go/dockerbuild`](https://pkg.go.dev/github.com/pulumi/pulumi-docker-build/sdk/go/dockerbuild)
* .NET: [`Pulumi.DockerBuild`](https://www.nuget.org/packages/Pulumi.DockerBuild)
* Java: [`com.pulumi/docker-build`](https://central.sonatype.com/artifact/com.pulumi/docker-build)

## Configuring the provider

### Host

The `DOCKER_HOST` environment variable can be used to specify a custom build daemon's location.

```bash
$ export DOCKER_HOST=tcp://127.0.0.1:2376/
```

This can also be specified in your stack's configuration:

```bash
$ pulumi config set docker-build:host tcp://127.0.0.1:2376/
```

### Registries

The `registries` key configures credentials for one or more registries the provider can authenticate with. It is an array of objects with the following properties:

* `address` (required): The registry's address (e.g. `docker.io`).
* `username`: Username for the registry.
* `password`: Password or token for the registry.

Stack configuration suits long-lived credentials, such as a Docker Hub or GitHub Container Registry access token. Set it with `--path`, and use `--secret` for the password so it is encrypted:

```bash
$ pulumi config set --path 'docker-build:registries[0].address' docker.io
$ pulumi config set --path 'docker-build:registries[0].username' my-user
$ pulumi config set --path --secret 'docker-build:registries[0].password' my-token
```

Additional registries can be added at subsequent indexes (`registries[1]`, `registries[2]`, and so on). A stored token like this has to be rotated by hand.

### Pushing to a cloud registry

For a cloud registry, don't store a password in configuration. Have the program fetch a short-lived push token from the cloud provider your stack is already logged in to, and pass it to the `Image` resource's `registries` input. That leaves nothing to store or rotate.

| Cloud | Registry | Push credentials |
| --- | --- | --- |
| Google Cloud | Artifact Registry `Repository` | Username `oauth2accesstoken`, with `getClientConfig().accessToken` as the password |
| AWS | ECR `Repository` | `getAuthorizationToken` |
| Azure | Container Registry `Registry` with the admin user enabled | `listRegistryCredentials` |

#### Google Cloud Artifact Registry

{{< chooser language "typescript,python,go,csharp,java,yaml,hcl" >}}

{{% choosable language typescript %}}

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as docker_build from "@pulumi/docker-build";
import * as gcp from "@pulumi/gcp";

// A short-lived OAuth token from the stack's Google Cloud login.
const clientConfig = gcp.organizations.getClientConfigOutput({});
const repository = new gcp.artifactregistry.Repository("repository", {
    location: "us-central1",
    repositoryId: "my-images",
    format: "DOCKER",
});
const image = new docker_build.Image("image", {
    context: {
        location: "./app",
    },
    tags: [pulumi.interpolate`${repository.registryUri}/app:latest`],
    push: true,
    registries: [{
        address: pulumi.interpolate`${repository.location}-docker.pkg.dev`,
        username: "oauth2accesstoken",
        password: pulumi.secret(clientConfig.accessToken),
    }],
});
export const imageRef = image.ref;
```

{{% /choosable %}}

{{% choosable language python %}}

```python
import pulumi
import pulumi_docker_build as docker_build
import pulumi_gcp as gcp

# A short-lived OAuth token from the stack's Google Cloud login.
client_config = gcp.organizations.get_client_config_output()
repository = gcp.artifactregistry.Repository("repository",
    location="us-central1",
    repository_id="my-images",
    format="DOCKER")
image = docker_build.Image("image",
    context={
        "location": "./app",
    },
    tags=[repository.registry_uri.apply(lambda registry_uri: f"{registry_uri}/app:latest")],
    push=True,
    registries=[{
        "address": repository.location.apply(lambda location: f"{location}-docker.pkg.dev"),
        "username": "oauth2accesstoken",
        "password": pulumi.Output.secret(client_config.access_token),
    }])
pulumi.export("imageRef", image.ref)
```

{{% /choosable %}}

{{% choosable language go %}}

```go
package main

import (
	"fmt"

	"github.com/pulumi/pulumi-docker-build/sdk/go/dockerbuild"
	"github.com/pulumi/pulumi-gcp/sdk/v10/go/gcp/artifactregistry"
	"github.com/pulumi/pulumi-gcp/sdk/v10/go/gcp/organizations"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		// A short-lived OAuth token from the stack's Google Cloud login.
		clientConfig := organizations.GetClientConfigOutput(ctx)
		repository, err := artifactregistry.NewRepository(ctx, "repository", &artifactregistry.RepositoryArgs{
			Location:     pulumi.String("us-central1"),
			RepositoryId: pulumi.String("my-images"),
			Format:       pulumi.String("DOCKER"),
		})
		if err != nil {
			return err
		}
		image, err := dockerbuild.NewImage(ctx, "image", &dockerbuild.ImageArgs{
			Context: &dockerbuild.BuildContextArgs{
				Location: pulumi.String("./app"),
			},
			Tags: pulumi.StringArray{
				repository.RegistryUri.ApplyT(func(registryUri string) (string, error) {
					return fmt.Sprintf("%v/app:latest", registryUri), nil
				}).(pulumi.StringOutput),
			},
			Push: pulumi.Bool(true),
			Registries: dockerbuild.RegistryArray{
				&dockerbuild.RegistryArgs{
					Address: repository.Location.ApplyT(func(location string) (string, error) {
						return fmt.Sprintf("%v-docker.pkg.dev", location), nil
					}).(pulumi.StringOutput),
					Username: pulumi.String("oauth2accesstoken"),
					Password: pulumi.ToSecret(clientConfig.AccessToken()).(pulumi.StringOutput),
				},
			},
		})
		if err != nil {
			return err
		}
		ctx.Export("imageRef", image.Ref)
		return nil
	})
}
```

{{% /choosable %}}

{{% choosable language csharp %}}

```csharp
using System.Collections.Generic;
using Pulumi;
using DockerBuild = Pulumi.DockerBuild;
using Gcp = Pulumi.Gcp;

return await Deployment.RunAsync(() =>
{
    // A short-lived OAuth token from the stack's Google Cloud login.
    var clientConfig = Gcp.Organizations.GetClientConfig.Invoke();

    var repository = new Gcp.ArtifactRegistry.Repository("repository", new()
    {
        Location = "us-central1",
        RepositoryId = "my-images",
        Format = "DOCKER",
    });

    var image = new DockerBuild.Image("image", new()
    {
        Context = new DockerBuild.Inputs.BuildContextArgs
        {
            Location = "./app",
        },
        Tags = new[]
        {
            repository.RegistryUri.Apply(registryUri => $"{registryUri}/app:latest"),
        },
        Push = true,
        Registries = new[]
        {
            new DockerBuild.Inputs.RegistryArgs
            {
                Address = repository.Location.Apply(location => $"{location}-docker.pkg.dev"),
                Username = "oauth2accesstoken",
                Password = Output.CreateSecret(clientConfig.Apply(getClientConfigResult => getClientConfigResult.AccessToken)),
            },
        },
    });

    return new Dictionary<string, object?>
    {
        ["imageRef"] = image.Ref,
    };
});
```

{{% /choosable %}}

{{% choosable language java %}}

```java
package myproject;

import com.pulumi.Context;
import com.pulumi.Pulumi;
import com.pulumi.core.Output;
import com.pulumi.gcp.organizations.OrganizationsFunctions;
import com.pulumi.gcp.artifactregistry.Repository;
import com.pulumi.gcp.artifactregistry.RepositoryArgs;
import com.pulumi.dockerbuild.Image;
import com.pulumi.dockerbuild.ImageArgs;
import com.pulumi.dockerbuild.inputs.BuildContextArgs;
import com.pulumi.dockerbuild.inputs.RegistryArgs;
import java.util.List;

public class App {
    public static void main(String[] args) {
        Pulumi.run(App::stack);
    }

    public static void stack(Context ctx) {
        // A short-lived OAuth token from the stack's Google Cloud login.
        final var clientConfig = OrganizationsFunctions.getClientConfig();

        var repository = new Repository("repository", RepositoryArgs.builder()
            .location("us-central1")
            .repositoryId("my-images")
            .format("DOCKER")
            .build());

        var image = new Image("image", ImageArgs.builder()
            .context(BuildContextArgs.builder()
                .location("./app")
                .build())
            .tags(repository.registryUri().applyValue(_registryUri -> List.of(String.format("%s/app:latest", _registryUri))))
            .push(true)
            .registries(RegistryArgs.builder()
                .address(repository.location().applyValue(_location -> String.format("%s-docker.pkg.dev", _location)))
                .username("oauth2accesstoken")
                .password(clientConfig.applyValue(_clientConfig -> _clientConfig.accessToken()).asSecret())
                .build())
            .build());

        ctx.export("imageRef", image.ref());
    }
}
```

{{% /choosable %}}

{{% choosable language yaml %}}

```yaml
name: gcp-artifact-registry
runtime: yaml
resources:
  # An Artifact Registry repository for Docker images.
  repository:
    type: gcp:artifactregistry:Repository
    properties:
      location: us-central1
      repositoryId: my-images
      format: DOCKER
  # Build the image and push it to the repository.
  image:
    type: docker-build:Image
    properties:
      context:
        location: ./app
      tags:
        - ${repository.registryUri}/app:latest
      push: true
      registries:
        - address: ${repository.location}-docker.pkg.dev
          username: oauth2accesstoken
          password:
            fn::secret: ${clientConfig.accessToken}
variables:
  # A short-lived OAuth token from the stack's Google Cloud login.
  clientConfig:
    fn::gcp:organizations:getClientConfig: {}
outputs:
  imageRef: ${image.ref}
```

{{% /choosable %}}

{{% choosable language hcl %}}

```hcl
terraform {
  required_providers {
    docker-build = {
      source = "pulumi/docker-build"
    }
    gcp = {
      source = "pulumi/gcp"
    }
  }
}

# A short-lived OAuth token from the stack's Google Cloud login.
data "gcp_organizations_client_config" "client-config" {
}

# An Artifact Registry repository for Docker images.
resource "gcp_artifactregistry_repository" "repository" {
  location      = "us-central1"
  repository_id = "my-images"
  format        = "DOCKER"
}

# Build the image and push it to the repository.
resource "docker-build_image" "image" {
  context = {
    location = "./app"
  }
  tags = ["${gcp_artifactregistry_repository.repository.registry_uri}/app:latest"]
  push = true
  registries {
    address  = "${gcp_artifactregistry_repository.repository.location}-docker.pkg.dev"
    username = "oauth2accesstoken"
    password = sensitive(data.gcp_organizations_client_config.client-config.access_token)
  }
}

output "imageRef" {
  value = docker-build_image.image.ref
}
```

{{% /choosable %}}

{{< /chooser >}}

#### Amazon ECR

{{< chooser language "typescript,python,go,csharp,java,yaml,hcl" >}}

{{% choosable language typescript %}}

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";
import * as docker_build from "@pulumi/docker-build";

const repository = new aws.ecr.Repository("repository", {forceDelete: true});
// A short-lived ECR login from the stack's AWS credentials.
const token = aws.ecr.getAuthorizationTokenOutput({
    registryId: repository.registryId,
});
const image = new docker_build.Image("image", {
    context: {
        location: "./app",
    },
    tags: [pulumi.interpolate`${repository.repositoryUrl}:latest`],
    push: true,
    registries: [{
        address: repository.repositoryUrl,
        username: token.userName,
        password: pulumi.secret(token.password),
    }],
});
export const imageRef = image.ref;
```

{{% /choosable %}}

{{% choosable language python %}}

```python
import pulumi
import pulumi_aws as aws
import pulumi_docker_build as docker_build

repository = aws.ecr.Repository("repository", force_delete=True)
# A short-lived ECR login from the stack's AWS credentials.
token = aws.ecr.get_authorization_token_output(registry_id=repository.registry_id)
image = docker_build.Image("image",
    context={
        "location": "./app",
    },
    tags=[repository.repository_url.apply(lambda repository_url: f"{repository_url}:latest")],
    push=True,
    registries=[{
        "address": repository.repository_url,
        "username": token.user_name,
        "password": pulumi.Output.secret(token.password),
    }])
pulumi.export("imageRef", image.ref)
```

{{% /choosable %}}

{{% choosable language go %}}

```go
package main

import (
	"fmt"

	"github.com/pulumi/pulumi-aws/sdk/v7/go/aws/ecr"
	"github.com/pulumi/pulumi-docker-build/sdk/go/dockerbuild"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		repository, err := ecr.NewRepository(ctx, "repository", &ecr.RepositoryArgs{
			ForceDelete: pulumi.Bool(true),
		})
		if err != nil {
			return err
		}
		// A short-lived ECR login from the stack's AWS credentials.
		token := ecr.GetAuthorizationTokenOutput(ctx, ecr.GetAuthorizationTokenOutputArgs{
			RegistryId: repository.RegistryId,
		}, nil)
		image, err := dockerbuild.NewImage(ctx, "image", &dockerbuild.ImageArgs{
			Context: &dockerbuild.BuildContextArgs{
				Location: pulumi.String("./app"),
			},
			Tags: pulumi.StringArray{
				repository.RepositoryUrl.ApplyT(func(repositoryUrl string) (string, error) {
					return fmt.Sprintf("%v:latest", repositoryUrl), nil
				}).(pulumi.StringOutput),
			},
			Push: pulumi.Bool(true),
			Registries: dockerbuild.RegistryArray{
				&dockerbuild.RegistryArgs{
					Address:  repository.RepositoryUrl,
					Username: token.UserName(),
					Password: pulumi.ToSecret(token.Password()).(pulumi.StringOutput),
				},
			},
		})
		if err != nil {
			return err
		}
		ctx.Export("imageRef", image.Ref)
		return nil
	})
}
```

{{% /choosable %}}

{{% choosable language csharp %}}

```csharp
using System.Collections.Generic;
using Pulumi;
using Aws = Pulumi.Aws;
using DockerBuild = Pulumi.DockerBuild;

return await Deployment.RunAsync(() =>
{
    var repository = new Aws.Ecr.Repository("repository", new()
    {
        ForceDelete = true,
    });

    // A short-lived ECR login from the stack's AWS credentials.
    var token = Aws.Ecr.GetAuthorizationToken.Invoke(new()
    {
        RegistryId = repository.RegistryId,
    });

    var image = new DockerBuild.Image("image", new()
    {
        Context = new DockerBuild.Inputs.BuildContextArgs
        {
            Location = "./app",
        },
        Tags = new[]
        {
            repository.RepositoryUrl.Apply(repositoryUrl => $"{repositoryUrl}:latest"),
        },
        Push = true,
        Registries = new[]
        {
            new DockerBuild.Inputs.RegistryArgs
            {
                Address = repository.RepositoryUrl,
                Username = token.Apply(getAuthorizationTokenResult => getAuthorizationTokenResult.UserName),
                Password = Output.CreateSecret(token.Apply(getAuthorizationTokenResult => getAuthorizationTokenResult.Password)),
            },
        },
    });

    return new Dictionary<string, object?>
    {
        ["imageRef"] = image.Ref,
    };
});
```

{{% /choosable %}}

{{% choosable language java %}}

```java
package myproject;

import com.pulumi.Context;
import com.pulumi.Pulumi;
import com.pulumi.core.Output;
import com.pulumi.aws.ecr.Repository;
import com.pulumi.aws.ecr.RepositoryArgs;
import com.pulumi.aws.ecr.EcrFunctions;
import com.pulumi.aws.ecr.inputs.GetAuthorizationTokenArgs;
import com.pulumi.dockerbuild.Image;
import com.pulumi.dockerbuild.ImageArgs;
import com.pulumi.dockerbuild.inputs.BuildContextArgs;
import com.pulumi.dockerbuild.inputs.RegistryArgs;
import java.util.List;

public class App {
    public static void main(String[] args) {
        Pulumi.run(App::stack);
    }

    public static void stack(Context ctx) {
        var repository = new Repository("repository", RepositoryArgs.builder()
            .forceDelete(true)
            .build());

        // A short-lived ECR login from the stack's AWS credentials.
        final var token = EcrFunctions.getAuthorizationToken(GetAuthorizationTokenArgs.builder()
            .registryId(repository.registryId())
            .build());

        var image = new Image("image", ImageArgs.builder()
            .context(BuildContextArgs.builder()
                .location("./app")
                .build())
            .tags(repository.repositoryUrl().applyValue(_repositoryUrl -> List.of(String.format("%s:latest", _repositoryUrl))))
            .push(true)
            .registries(RegistryArgs.builder()
                .address(repository.repositoryUrl())
                .username(token.applyValue(_token -> _token.userName()))
                .password(token.applyValue(_token -> _token.password()).asSecret())
                .build())
            .build());

        ctx.export("imageRef", image.ref());
    }
}
```

{{% /choosable %}}

{{% choosable language yaml %}}

```yaml
name: aws-ecr
runtime: yaml
resources:
  # An ECR repository for the image.
  repository:
    type: aws:ecr:Repository
    properties:
      forceDelete: true
  # Build the image and push it to the repository.
  image:
    type: docker-build:Image
    properties:
      context:
        location: ./app
      tags:
        - ${repository.repositoryUrl}:latest
      push: true
      registries:
        - address: ${repository.repositoryUrl}
          username: ${token.userName}
          password:
            fn::secret: ${token.password}
variables:
  # A short-lived ECR login from the stack's AWS credentials.
  token:
    fn::aws:ecr:getAuthorizationToken:
      registryId: ${repository.registryId}
outputs:
  imageRef: ${image.ref}
```

{{% /choosable %}}

{{% choosable language hcl %}}

```hcl
terraform {
  required_providers {
    aws = {
      source = "pulumi/aws"
    }
    docker-build = {
      source = "pulumi/docker-build"
    }
  }
}

# An ECR repository for the image.
resource "aws_ecr_repository" "repository" {
  force_delete = true
}

# A short-lived ECR login from the stack's AWS credentials.
data "aws_ecr_authorization_token" "token" {
  registry_id = aws_ecr_repository.repository.registry_id
}

# Build the image and push it to the repository.
resource "docker-build_image" "image" {
  context = {
    location = "./app"
  }
  tags = ["${aws_ecr_repository.repository.repository_url}:latest"]
  push = true
  registries {
    address  = aws_ecr_repository.repository.repository_url
    username = data.aws_ecr_authorization_token.token.user_name
    password = sensitive(data.aws_ecr_authorization_token.token.password)
  }
}

output "imageRef" {
  value = docker-build_image.image.ref
}
```

{{% /choosable %}}

{{< /chooser >}}

#### Azure Container Registry

{{< chooser language "typescript,python,go,csharp,java,yaml,hcl" >}}

{{% choosable language typescript %}}

```typescript
import * as pulumi from "@pulumi/pulumi";
import * as azure_native from "@pulumi/azure-native";
import * as docker_build from "@pulumi/docker-build";

const resourceGroup = new azure_native.resources.ResourceGroup("resourceGroup", {});
// The admin user lets the push authenticate with a username and password.
const registry = new azure_native.containerregistry.Registry("registry", {
    resourceGroupName: resourceGroup.name,
    sku: {
        name: azure_native.containerregistry.SkuName.Basic,
    },
    adminUserEnabled: true,
});
// Fetch the registry's admin credentials.
const credentials = azure_native.containerregistry.listRegistryCredentialsOutput({
    resourceGroupName: resourceGroup.name,
    registryName: registry.name,
});
const image = new docker_build.Image("image", {
    context: {
        location: "./app",
    },
    tags: [pulumi.interpolate`${registry.loginServer}/app:latest`],
    push: true,
    registries: [{
        address: registry.loginServer,
        username: credentials.username,
        password: pulumi.secret(credentials.apply(credentials => credentials.passwords?.[0]?.value)),
    }],
});
export const imageRef = image.ref;
```

{{% /choosable %}}

{{% choosable language python %}}

```python
import pulumi
import pulumi_azure_native as azure_native
import pulumi_docker_build as docker_build

resource_group = azure_native.resources.ResourceGroup("resourceGroup")
# The admin user lets the push authenticate with a username and password.
registry = azure_native.containerregistry.Registry("registry",
    resource_group_name=resource_group.name,
    sku={
        "name": azure_native.containerregistry.SkuName.BASIC,
    },
    admin_user_enabled=True)
# Fetch the registry's admin credentials.
credentials = azure_native.containerregistry.list_registry_credentials_output(resource_group_name=resource_group.name,
    registry_name=registry.name)
image = docker_build.Image("image",
    context={
        "location": "./app",
    },
    tags=[registry.login_server.apply(lambda login_server: f"{login_server}/app:latest")],
    push=True,
    registries=[{
        "address": registry.login_server,
        "username": credentials.username,
        "password": pulumi.Output.secret(credentials.passwords[0].value),
    }])
pulumi.export("imageRef", image.ref)
```

{{% /choosable %}}

{{% choosable language go %}}

```go
package main

import (
	"fmt"

	containerregistry "github.com/pulumi/pulumi-azure-native-sdk/containerregistry/v3"
	resources "github.com/pulumi/pulumi-azure-native-sdk/resources/v3"
	"github.com/pulumi/pulumi-docker-build/sdk/go/dockerbuild"
	"github.com/pulumi/pulumi/sdk/v3/go/pulumi"
)

func main() {
	pulumi.Run(func(ctx *pulumi.Context) error {
		resourceGroup, err := resources.NewResourceGroup(ctx, "resourceGroup", nil)
		if err != nil {
			return err
		}
		// The admin user lets the push authenticate with a username and password.
		registry, err := containerregistry.NewRegistry(ctx, "registry", &containerregistry.RegistryArgs{
			ResourceGroupName: resourceGroup.Name,
			Sku: &containerregistry.SkuArgs{
				Name: pulumi.String(containerregistry.SkuNameBasic),
			},
			AdminUserEnabled: pulumi.Bool(true),
		})
		if err != nil {
			return err
		}
		// Fetch the registry's admin credentials.
		credentials := containerregistry.ListRegistryCredentialsOutput(ctx, containerregistry.ListRegistryCredentialsOutputArgs{
			ResourceGroupName: resourceGroup.Name,
			RegistryName:      registry.Name,
		}, nil)
		image, err := dockerbuild.NewImage(ctx, "image", &dockerbuild.ImageArgs{
			Context: &dockerbuild.BuildContextArgs{
				Location: pulumi.String("./app"),
			},
			Tags: pulumi.StringArray{
				registry.LoginServer.ApplyT(func(loginServer string) (string, error) {
					return fmt.Sprintf("%v/app:latest", loginServer), nil
				}).(pulumi.StringOutput),
			},
			Push: pulumi.Bool(true),
			Registries: dockerbuild.RegistryArray{
				&dockerbuild.RegistryArgs{
					Address:  registry.LoginServer,
					Username: credentials.Username(),
					Password: pulumi.ToSecret(credentials.Passwords().Index(pulumi.Int(0)).Value()).(pulumi.StringPtrOutput),
				},
			},
		})
		if err != nil {
			return err
		}
		ctx.Export("imageRef", image.Ref)
		return nil
	})
}
```

{{% /choosable %}}

{{% choosable language csharp %}}

```csharp
using System.Collections.Generic;
using Pulumi;
using AzureNative = Pulumi.AzureNative;
using DockerBuild = Pulumi.DockerBuild;

return await Deployment.RunAsync(() =>
{
    var resourceGroup = new AzureNative.Resources.ResourceGroup("resourceGroup");

    // The admin user lets the push authenticate with a username and password.
    var registry = new AzureNative.ContainerRegistry.Registry("registry", new()
    {
        ResourceGroupName = resourceGroup.Name,
        Sku = new AzureNative.ContainerRegistry.Inputs.SkuArgs
        {
            Name = AzureNative.ContainerRegistry.SkuName.Basic,
        },
        AdminUserEnabled = true,
    });

    // Fetch the registry's admin credentials.
    var credentials = AzureNative.ContainerRegistry.ListRegistryCredentials.Invoke(new()
    {
        ResourceGroupName = resourceGroup.Name,
        RegistryName = registry.Name,
    });

    var image = new DockerBuild.Image("image", new()
    {
        Context = new DockerBuild.Inputs.BuildContextArgs
        {
            Location = "./app",
        },
        Tags = new[]
        {
            registry.LoginServer.Apply(loginServer => $"{loginServer}/app:latest"),
        },
        Push = true,
        Registries = new[]
        {
            new DockerBuild.Inputs.RegistryArgs
            {
                Address = registry.LoginServer,
                Username = credentials.Apply(listRegistryCredentialsResult => listRegistryCredentialsResult.Username),
                Password = Output.CreateSecret(credentials.Apply(listRegistryCredentialsResult => listRegistryCredentialsResult.Passwords[0]?.Value)),
            },
        },
    });

    return new Dictionary<string, object?>
    {
        ["imageRef"] = image.Ref,
    };
});
```

{{% /choosable %}}

{{% choosable language java %}}

```java
package myproject;

import com.pulumi.Context;
import com.pulumi.Pulumi;
import com.pulumi.core.Output;
import com.pulumi.azurenative.resources.ResourceGroup;
import com.pulumi.azurenative.containerregistry.Registry;
import com.pulumi.azurenative.containerregistry.RegistryArgs;
import com.pulumi.azurenative.containerregistry.enums.SkuName;
import com.pulumi.azurenative.containerregistry.inputs.SkuArgs;
import com.pulumi.azurenative.containerregistry.ContainerregistryFunctions;
import com.pulumi.azurenative.containerregistry.inputs.ListRegistryCredentialsArgs;
import com.pulumi.dockerbuild.Image;
import com.pulumi.dockerbuild.ImageArgs;
import com.pulumi.dockerbuild.inputs.BuildContextArgs;
import java.util.List;

public class App {
    public static void main(String[] args) {
        Pulumi.run(App::stack);
    }

    public static void stack(Context ctx) {
        var resourceGroup = new ResourceGroup("resourceGroup");

        // The admin user lets the push authenticate with a username and password.
        var registry = new Registry("registry", RegistryArgs.builder()
            .resourceGroupName(resourceGroup.name())
            .sku(SkuArgs.builder()
                .name(SkuName.Basic)
                .build())
            .adminUserEnabled(true)
            .build());

        // Fetch the registry's admin credentials.
        final var credentials = ContainerregistryFunctions.listRegistryCredentials(ListRegistryCredentialsArgs.builder()
            .resourceGroupName(resourceGroup.name())
            .registryName(registry.name())
            .build());

        var image = new Image("image", ImageArgs.builder()
            .context(BuildContextArgs.builder()
                .location("./app")
                .build())
            .tags(registry.loginServer().applyValue(_loginServer -> List.of(String.format("%s/app:latest", _loginServer))))
            .push(true)
            .registries(com.pulumi.dockerbuild.inputs.RegistryArgs.builder()
                .address(registry.loginServer())
                .username(credentials.applyValue(_credentials -> _credentials.username().orElseThrow()))
                .password(credentials.applyValue(_credentials -> _credentials.passwords().get(0).value().orElseThrow()).asSecret())
                .build())
            .build());

        ctx.export("imageRef", image.ref());
    }
}
```

{{% /choosable %}}

{{% choosable language yaml %}}

```yaml
name: azure-acr
runtime: yaml
resources:
  resourceGroup:
    type: azure-native:resources:ResourceGroup
  # The admin user lets the push authenticate with a username and password.
  registry:
    type: azure-native:containerregistry:Registry
    properties:
      resourceGroupName: ${resourceGroup.name}
      sku:
        name: Basic
      adminUserEnabled: true
  # Build the image and push it to the registry.
  image:
    type: docker-build:Image
    properties:
      context:
        location: ./app
      tags:
        - ${registry.loginServer}/app:latest
      push: true
      registries:
        - address: ${registry.loginServer}
          username: ${credentials.username}
          password:
            fn::secret: ${credentials.passwords[0].value}
variables:
  # Fetch the registry's admin credentials.
  credentials:
    fn::azure-native:containerregistry:listRegistryCredentials:
      resourceGroupName: ${resourceGroup.name}
      registryName: ${registry.name}
outputs:
  imageRef: ${image.ref}
```

{{% /choosable %}}

{{% choosable language hcl %}}

```hcl
terraform {
  required_providers {
    azure-native = {
      source = "pulumi/azure-native"
    }
    docker-build = {
      source = "pulumi/docker-build"
    }
  }
}

resource "azure-native_resources_resource_group" "resource-group" {
}

# The admin user lets the push authenticate with a username and password.
resource "azure-native_containerregistry_registry" "registry" {
  resource_group_name = azure-native_resources_resource_group.resource-group.name
  sku = {
    name = "Basic"
  }
  admin_user_enabled = true
}

# Fetch the registry's admin credentials.
data "azure-native_containerregistry_list_registry_credentials" "credentials" {
  resource_group_name = azure-native_resources_resource_group.resource-group.name
  registry_name       = azure-native_containerregistry_registry.registry.name
}

# Build the image and push it to the registry.
resource "docker-build_image" "image" {
  context = {
    location = "./app"
  }
  tags = ["${azure-native_containerregistry_registry.registry.login_server}/app:latest"]
  push = true
  registries {
    address  = azure-native_containerregistry_registry.registry.login_server
    username = data.azure-native_containerregistry_list_registry_credentials.credentials.username
    password = sensitive(data.azure-native_containerregistry_list_registry_credentials.credentials.passwords[0].value)
  }
}

output "imageRef" {
  value = docker-build_image.image.ref
}
```

{{% /choosable %}}

{{< /chooser >}}
