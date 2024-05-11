Welcome to the Get-Outta-Town wiki!

To start using the Jupyter notebook (results.ipynb), you need to do 3 things (besides figure out how you're running the notebook):

1. Set up your Wikipedia API token (https://api.wikimedia.org/wiki/Getting_started_with_Wikimedia_APIs)
2. Set up your OpenAI API token (https://platform.openai.com/docs/quickstart)
3. Create a config.py file that looks like this:

```
token = 'Wikipedia API Token'
app = 'Whatever your heart desires'
OPENAI_API_KEY='I think you know what goes here'
```