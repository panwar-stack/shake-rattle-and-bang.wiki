Running a language model on a cloud virtual machine can be useful when a local computer does not have enough memory or GPU capacity. It can also help a development team test model behavior in a consistent Linux environment.

The difficult part is not only starting the model. A useful deployment workflow must also answer several operational questions.

- Where will the model run?
- How will the machine be created?
- How will users reach the model endpoint?
- Which network addresses will be allowed to connect?
- What happens to project data when the machine is terminated?
- How will the environment be removed when testing is complete?

The `aws-ec2-vm.sh` script provides a practical foundation for this workflow. It can create an Amazon Linux 2023 virtual machine, attach persistent storage, configure network access, and optionally provision Ollama with a selected model.

It is not a complete production deployment platform. It does not provide application authentication, request metering, automatic scaling, model monitoring, or a managed application programming interface gateway.

Its value is narrower and more practical. It gives developers a repeatable way to create a temporary model environment without manually assembling every Amazon Web Services resource.

## The Deployment Use Case
Consider a developer who wants to evaluate the `gemma3:4b` model on a graphics processing unit enabled Amazon EC2 instance.

The developer needs an environment that can
1. Create the required virtual machine.
2. Install and provision Ollama.
3. Download the selected model.
4. Restrict access to a known network.
5. Preserve project files separately from the disposable operating system disk.
6. Stop or remove the environment when the evaluation ends.

The deployment command can look like this:

**```sh**
**./aws-ec2-vm.sh create mlbox \**
  **--model gemma3:4b \**
  **--instance-type g6.xlarge \**
  **--cidr 203.0.113.0/24**
**```**

This command creates a managed virtual machine named `mlbox`, selects the `g6.xlarge` instance type, provisions Ollama, and prepares the selected model.

The network range supplied through `--cidr` determines which source addresses can reach the exposed service.

This is important because an Ollama endpoint created through this workflow does not include application level authentication. Network restrictions are therefore a primary access control.

## Why the Instance Type Matters

Model deployment requirements vary significantly.
A small model may run on a central processing unit instance, although response generation may be slow. A larger model may require more memory or a graphics processing unit.

The instance type should be selected based on
1. Model size.
2. Available system memory.
3. Available graphics processing memory.
4. Expected request volume.
5. Required response speed.
6. Budget.

The example uses `g6.xlarge` because it is suitable for workloads that benefit from graphics processing acceleration. It should still be treated as an example rather than a universal recommendation.

A developer should confirm that the selected model fits within the available memory and that the expected usage justifies the hourly cost.
For a short evaluation, a graphics processing unit instance may be practical because it can be started only when needed.
For a continuously available application, cost, capacity, monitoring, and scaling requirements need a broader deployment design.

## Restricting Access to the Model

The following option limits access to the specified network:

**```sh**
**--cidr 203.0.113.0/24**
**```**

A Classless Inter Domain Routing range controls which source addresses are permitted through the managed security group.
A smaller range provides tighter access.
For example, access from one public Internet Protocol address can be represented as:

```text
203.0.113.10/32
```

A model environment intended for one developer could therefore be created with:

**```sh**
**./aws-ec2-vm.sh create mlbox \**
  **--model gemma3:4b \**
  **--instance-type g6.xlarge \**
  **--cidr 203.0.113.10/32**
**```**

This is safer than allowing access from every Internet address.

A broad range can expose the model endpoint to unintended users. Since the endpoint does not provide application level authentication, anyone permitted by the network rule may be able to send requests.

The safest practical approach is to
1. Allow only the smallest required network range.
2. Avoid exposing the endpoint when it is not being used.
3. Remove unnecessary ingress rules after testing.
4. Stop or terminate the instance when the evaluation ends.
5. Add a separate authenticated service layer before using the endpoint in a wider application.

Developer can connect to the instance via

```sh
./aws-ec2-vm.sh ssh mlbox
```


## Connecting an Application to the Model

Once Ollama is running, an application can send requests to its network endpoint.

A basic request might be made with `curl`:

```sh
curl http://<model-host>:11434/api/generate \
  -d '{
    "model": "gemma3:4b",
    "prompt": "Explain the purpose of persistent cloud storage.",
    "stream": true
  }'
```

The `<model-host>` value should be replaced with the reachable address of the virtual machine.

The calling machine must be inside the network range permitted by the security group.

This request is useful for confirming that
1. The Ollama service is running.
2. The selected model is available.
3. The endpoint can be reached.
4. The security group allows the current source address.
5. The model can return a complete response.

A development application can use the same endpoint.

For example, a small Python service could send the prompt supplied by a user to Ollama and return the generated response.

The important architectural distinction is that Ollama is the model service. A separate application should handle user accounts, authorization, input validation, logging, rate limits, and business rules.

## Running a Remote Model Check

The virtual machine manager can also execute a command through SSH.

For example

```sh
./aws-ec2-vm.sh ssh mlbox -- curl http://localhost:11434/api/tags
```

This checks the local Ollama endpoint from inside the virtual machine.
Testing locally is useful when an external request fails. It helps separate two possible problems.

If the local request succeeds but the external request fails, the likely issue is related to the security group, source address, route, or public network access.
If the local request also fails, the issue is more likely related to Ollama, the model installation, or the service process.

A generation request can also be tested from inside the machine

```sh
./aws-ec2-vm.sh ssh mlbox -- \
  curl http://localhost:11434/api/generate \
  -d '{"model":"gemma3:4b","prompt":"Write one sentence about cloud development.","stream":false}'
```

This provides a simple deployment verification before an application is connected.

## Controlling the Cost of Model Testing

GPU instances can generate meaningful charges while they are running.

The current environment status can be inspected with:

```sh
./aws-ec2-vm.sh status mlbox
```

When the model is not required, the instance can be stopped:

```sh
./aws-ec2-vm.sh stop mlbox
```

It can later be started again

```sh
./aws-ec2-vm.sh start mlbox
```

The developer can reconnect after the instance is running:

```sh
./aws-ec2-vm.sh ssh mlbox
```

Stopping the instance reduces compute usage, but it does not necessarily remove every charge. Persistent storage and some networking resources may continue to generate costs.

The deployment workflow should therefore include regular checks for
1. Running instances.
2. Attached storage volumes.
3. Public Internet Protocol address charges.
4. Unused security groups.
5. Old development environments.
6. Large model files and test data.

## Termination and Permanent Cleanup

The toolkit provides different cleanup levels.
The following command terminates the virtual machine while preserving the managed persistent data volume:

```sh
./aws-ec2-vm.sh terminate mlbox
```

This is useful when the current machine is no longer needed but project files under `/data` must remain available.

The following command performs permanent cleanup

```sh
./aws-ec2-vm.sh clean mlbox
```

The `clean` action removes the managed instance, persistent volume, security group, key pair, local state, generated keys, known host entries, and managed mount artifacts.

It should only be used when the environment and its persistent data are no longer needed.

A practical decision rule is

Use `stop` when the same machine will be used again.
Use `terminate` when the machine can be replaced but the data must remain.
Use `clean` when the entire environment and all managed data can be permanently deleted.

## Where This Deployment Pattern Fits

This workflow is well suited to
1. Personal model experiments.
2. Prompt testing.
3. Internal demonstrations.
4. Temporary application development.
5. Model compatibility checks.
6. GPU based prototyping.
7. Short lived evaluation environments.
8. Development environments that need persistent project storage.

It is less suitable as a complete solution for
1. Public production services.
2. Applications that require user authentication.
3. High availability systems.
4. Automatically scaled workloads.
5. Environments with formal compliance requirements.
6. Services requiring detailed request monitoring.
7. Multi tenant applications.
8. Large scale model serving.

Those use cases require additional infrastructure around the model endpoint.

## A Practical Deployment Sequence

A complete evaluation workflow can be organized into the following sequence.

Configure Amazon Web Services access:

```sh
./aws-ec2-vm.sh setup \
  --profile dev \
  --region us-east-1
```

Create the model environment:

```sh
./aws-ec2-vm.sh create mlbox \
  --model gemma3:4b \
  --instance-type g6.xlarge \
  --cidr 203.0.113.10/32
```

Connect to the machine:

```sh
./aws-ec2-vm.sh ssh mlbox
```

Verify the Ollama service/Run a model request

```sh
curl http://localhost:11434/api/generate \
  -d '{
    "model": "gemma3:4b",
    "prompt": "Summarize the purpose of this development environment.",
    "stream": false
  }'
```

Stop the machine when testing is complete:

```sh
./aws-ec2-vm.sh stop mlbox
```

This sequence provides a repeatable model evaluation environment without requiring the developer to manually create each Amazon Web Services resource.
