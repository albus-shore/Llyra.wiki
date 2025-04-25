# 🗝️ Usage

---

## 🧩 Initialize

Currently, `Llyra` provides a local LLaMA-based inference engine through the `Model` class in Python.

To work with `Llyra`, you should:

1. Prepare a valid config file for package to load.
2. Initialize an object of `Model` class with config file.

### Initialize with default path
By default, `Llyra` looks for the config file at `./config/config.json`.

If you place your config file there, you can initialize simply like:
```python
from llyra import Model

model = Model()
```

### Initialize with custom path
If you place your config file with a custom path, you can also specify a custom path to your config:
```python
from llyra import Model

model = Model('path_to_your_config_file')
```

Each `Model` instance represents a single LLM inference agent, allowing you to spin up multiple agents with different configurations and strategies as needed in your program.

---

## 🔄 Inference

`Llyra` supports two modes of inference: `single-call` and `iterative chat`.

Both rely on a strategy setting defined in your strategy file or provided directly as arguments.

### Single call inference 
'Llyra' provides `call( )` method to run single call LLM inference.

If your strategy file includes call inference strategy, you can run single call LLM inference like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.call(message)

print(response)
```

You can also override the strategy or set it directly without the strategy in strategy file via following arguments:

  - `input_role`: Indicate the role of message.
  - `output_role`: Indicate the role of LLM response.
  - `stop`: Indicate the stop token of LLM inference.
  - `max_token`: Indicate the limit for number of LLM generating tokens.
  - `temperature`: Indicate the temperature of LLM inference.

Simply passing any of these arguments directly to the `call()` method, like:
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

> ⚠️ Note: `temperature` must be explicitly set either in the strategy file or as a parameter — `Llyra` does not provide a default value.

### Iterative chat inference
'Llyra' provides `chat( )` to run iterative chat LLM inference with managing chat history internally.

If your strategy file includes chat inference strategy, you can run iterative chat inference by passing two arguments:

  - `message`: Indicate the query content of the iteration.
  - `keep`: Indicate whether continuing last chat iteration. Passing `True` to continue last chat iteration, `False` to create a new one.

simply like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

response = model.chat(message=message, keep=True)

print(response)
```

You can also override the strategy or set it directly without the strategy in strategy file via following arguments:

  - `addition`: Indicate the content of additional prompt.
  - `prompt_role`: Indicate the role of additional prompt.
  - `input_role`: Indicate the role of message.
  - `output_role`: Indicate the role of LLM response.
  - `stop`: Indicate the stop token of LLM inference.
  - `max_token`: Indicate the limit for number of LLM generating tokens.
  - `temperature`: Indicate the temperature of LLM inference.

Simply passing any of these arguments directly to the `chat()` method, like:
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
> ⚠️ Note: `temperature` is required, and `input_role`, `output_role`, and `prompt_role`, when providing an additional prompt, are also  necessary.

To inference with additional iteration history, 'chat( )' method provides an arbitrary list argument:
  - `*iteration`
which requires your iteration history is `llama-cpp-python` compatible, like:
```python
{ 'role': 'user', 'content': 'Greeting, please introduce yourself.'}
```

You can pass previous iterations using the argument, like:
```python
from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

iteration = { 'role': 'user', 'content': 'Greeting, please introduce yourself.'}

response = model.chat(message=message, keep=True, iteration)

print(response)
```

The `chat( )` method will return response just as the string that LLM generate in current iteration, for more detail record of inference or history iteration, you should check `log.history`.

---

## 📝 Record
All inference results are recorded in attribute `log.history` as a list of dictionaries:, you can check them like:
```python

from llyra import Model

model = Model()

message = 'Greeting, please introduce yourself.'

model.chat(message=message, keep=True)

print(model.log.history[0])
```

Each single record looks like this:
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

> 💡Iterative chat logs will update with every turn. You can use them to display live conversation history.
---



