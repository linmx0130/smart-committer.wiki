This manual describes all options you may set in the configuration file.

Here is an example of the configuration file.
```
[llm]
base_url = "https://api.siliconflow.cn/v1"
model = "Qwen/Qwen3-32B"
auth_token = "<AUTH_TOKEN_HERE>"
temperature = 0.7
enable_thinking = false

[editor]
command = "nvim"
```
## LLM
Configuration around the language model server.
### base_url
The OpenAI server base URL. For example, 
* OpenAI base URL is `https://api.openai.com/v1` 
* OpenRouter base URL is `https://api.openai.com/v1`
### auth_token
Authentication token from the API provider. If this field is not set, no authentication will be attached to the request.
### model
Name of the model to be used.
### temperature
Temperature parameters of the model, ranging from 0.0 to 1.0. A high temperature will result in a more creative but less accurate output.
### enable_thinking
This field should only be set for Qwen3 models to decide whether the thinking mode should be enabled. Setting this field may cause failures on other models.


## Editor
The configuration of the editor to use if `smart-committer` is invoked by `git` as an editor. 
### Command
The command to run the real editor. Set this field as if you're setting the editor for `git`.


