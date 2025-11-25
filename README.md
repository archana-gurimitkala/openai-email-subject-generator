# OpenAI Email Subject Line Generator

📧 AI-powered email subject line generator using OpenAI GPT-4. Automatically suggests professional, concise subject lines for your emails based on the email content. Perfect for improving email open rates and communication clarity.

## Features

- Generates professional email subject lines
- Uses OpenAI GPT-4o-mini for fast and cost-effective results
- Simple and easy to use Jupyter notebook interface
- Customizable system prompts
- No hardcoded API keys (uses environment variables)

## Installation

```bash
pip install openai python-dotenv
```

## Setup

1. Get your OpenAI API key from [OpenAI Platform](https://platform.openai.com/api-keys)

2. Set your API key:
   - **Option A**: Update the notebook and replace `"YOUR API KEY"` with your actual key (not recommended for production)
   - **Option B**: Use environment variable:
     ```bash
     export OPENAI_API_KEY="your-api-key-here"
     ```
   - **Option C**: Create a `.env` file:
     ```
     OPENAI_API_KEY=your-api-key-here
     ```

## Usage

1. Open the `OpenAI_email.ipynb` notebook
2. Update the `user_prompt` variable with your email content
3. Run all cells to generate a subject line

## Example

```python
user_prompt = """
Hi team,
Just a reminder that tomorrow we have our weekly sync meeting at 10am.
Please bring updates on your project progress.
Thanks,
Manager
"""
```

**Output**: `Weekly Sync Meeting Reminder - Tomorrow at 10 AM`

## Customization

- **Change the model**: Modify `model="gpt-4o-mini"` to use `gpt-4`, `gpt-4-turbo`, or other models
- **Adjust system prompt**: Modify `system_prompt` to change the style of suggestions
- **Process multiple emails**: Wrap the code in a loop to process multiple emails

## Model Options

- `gpt-4o-mini` (default) - Fast and cost-effective
- `gpt-4o` - More capable, higher cost
- `gpt-4-turbo` - Balanced performance
- `gpt-3.5-turbo` - Legacy option

## Requirements

- Python 3.8+
- openai library
- OpenAI API key

## Security Notes

⚠️ **Important**: Never commit your actual API key to version control. Always use environment variables or `.env` files (which should be in `.gitignore`).

## About

This project is part of my AI journey exploring modern AI tools and libraries. The notebook version provides an interactive way to experiment with email subject line generation.

## References

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [OpenAI Python Library](https://github.com/openai/openai-python)
