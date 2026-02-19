# About this model
### Name
llama3

### Params
8 Billion

### Specialization
General purpose, highly customizeable

# Creating a new brain
### Defineing a new brain file.
refer to example_brain.md you will customize the brian to be exactly like how you want

Use that format and save the brain file as brain_type.Modelfile

### Building the brain
Run the following command
```bash
ollama create brain_type -f brain_type.Modelfile
```

# Running a customized model with a brain
Once a brain is made, we can run the brain using the following command
```bash
ollama run brain_type
```