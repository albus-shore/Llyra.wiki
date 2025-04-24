# 🗝️ Usage

---

## 🧩 Initiate

Currently, `Llyra` provides local LLaMA inference engine as Python Class `Model`.

To work with `Llyra`, you should:

1. Prepare a valid config file for package to load.
2. Initiate an object of `Model` class with config file.

### Initiate with default path
`Llyra` has a default config file path `./config/config.json`.

If you place your config file with this path, you can initiate simply like:
```python
from llyra import Model

model = Model()
```
### Initiate with custom path
If you place your config file with a custom path, you can also initiate by passing the path as argument:
```python
from llyra import Model

model = Model('path_to_your_config_file')
```
The idea of `Llyra` design is treat one LLM inference agent as one `Llyra` object.

So, with this initiate way, you can initiate multiple LLM inference agents with different config and inference strategies in your program with your needs.

---

## 🔄 Inference

`Llyra` provides two methods to fulfill two different kind of LLM inference.

Both of them can load inference strategy they need from strategy file with the path provided in config file, or set inference strategy they need with input arguments.

### Single call inference 
'Llyra' provides `call( )` method to fulfill single call LLM inference.
Once you provide call inference strategy in your strategy file, you can fulfill single call LLM inference simply like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.call(message)

print(response)
```
If you didn't provide call inference strategy in your strategy file or you want to update call inference strategy within your program, `call( )` method provides following arguments to make that:

  - `input_role`: Indicate the role of message.
  - `output_role`: Indicate the role of LLM response.
  - `stop`: Indicate the stop token of LLM inference.
  - `max_token`: Indicate the limit for number of LLM generating tokens.
  - `temperature`: Indicate the temperature of LLM inference.

Simply passing some of them you need when calling `call( )` method, like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.call(message,
    input_role='user', output_role='assistant',
    stop='user', max_token=128,
    temperature=0.6)

print(response)
```

The `call( )` method will return response just as the string that LLM generate, for more detail record of inference, you should check `log.history`.

> 🚨You can't fulfill single call LLM inference without providing call inference strategy in your strategy file and manually setting them via `call( )` method, since `temperature` must be set for inference but `Llyra` doesn't provide default value of it.

### Iterative chat inference
'Llyra' provides `chat( )` to fulfill iterative chat LLM inference without needs of managing chat iteration history within your program.

Once you provide chat inference strategy in your strategy file, you can fulfill iterative chat inference by passing two arguments:

  - `message`: Indicate the query content of the iteration.
  - `keep`: Indicate whether continuing last chat iteration. Passing `True` to continue last chat iteration, `False` to create a new one.

simple like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.chat(message=message, keep=True)

print(response)
```

If you didn't provide chat inference strategy in your strategy file or you want to update chat inference strategy within your program, `chat( )` method provides following arguments to make that:

  - `addition`: Indicate the content of additional prompt.
  - `prompt_role`: Indicate the role of additional prompt.
  - `input_role`: Indicate the role of message.
  - `output_role`: Indicate the role of LLM response.
  - `stop`: Indicate the stop token of LLM inference.
  - `max_token`: Indicate the limit for number of LLM generating tokens.
  - `temperature`: Indicate the temperature of LLM inference.

Simply passing some of them you need when calling `chat( )` method, like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.chat(message=message, keep=True,
    addition='You are a friendly assistant.'
    prompt_role='system',input_role='user', output_role='assistant',
    stop='user', max_token=128,
    temperature=0.6)

print(response)
```
> 🚨You can't fulfill iterative chat LLM inference without providing chat inference strategy in your strategy file and manually setting them via `chat( )` method at the same time, since `temperature` must be set for inference but `Llyra` doesn't provide default value of it.
Also, without `input_role`, `output_role` and `prompt_role` only need when additional prompt being set, `Llyra` can't build structured prompt properly.

It's normal to make an iterative chat inference based on an iteration history. 

'chat( )' method provides an arbitrary list argument:
  - `*iteration`
to accept additional iteration history.

To work with this argument, you should make sure your iteration history is `llama-cpp-python` compatible, like:
```python
{ 'role': 'user', 'content': 'Greeting, please introduce yourself.'}
```
And passing them as single dictionaries, like
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

iteration = { 'role': 'user', 'content': 'Greeting, please introduce yourself.'}

response = model.chat(message=message, keep=True, iteration)

print(response)
```

---

## 📝 Record
All inference fulfilled by `Llyra` will be record by attribute `log.history`, whose value is a list, you can simply check them like:
```python

from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

model.chat(message=message, keep=True)

print(model.log.history[0])
```

Each single inference record will be formed like:
```python
{'id': 1,
 'type': 'chat',
 'create_at': 123456,
 'model': 'model',
 'prompt': 'You are a friendly assistant.',
 'role': {'prompt': 'system',
          'input': 'user',
          'output': 'assistant'},
 'iteration':[{'query': 'Greeting, please introduce yourself.',
               'response': 'Greeting, how can I assist you today?'}],
 'temperature': temperature,
 'strategy': strategy,
 }
```

> 💡Be aware of that the record of iterative chat inference will update with each single iteration, feel free to use this record for on-time chat history display.

---



