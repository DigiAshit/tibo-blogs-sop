# Tibo's Blog SOP Repository

This repository compiles all **91 blog posts** from Tibo's blog ([tmaker.io](https://www.tmaker.io)) into a single, clean, structured Markdown file.

The primary purpose of this repository is to provide a comprehensive knowledge base for another LLM to build business systems and Standard Operating Procedures (SOPs) based on the principles of **The E-Myth Revisited**.

## Contents

- `tibo_blogs_combined.md`: The single compilation containing all blog posts sorted chronologically (oldest to newest). Each post contains its title, publication date, original URL, and cleaned content (optimized for LLM ingestion).

## How to Use This with Other LLMs

To use this file to build systems and SOPs, load or paste the contents of `tibo_blogs_combined.md` into your LLM tool (e.g., Claude, ChatGPT, Gemini) and use a prompt like the following:

### Recommended System Builder Prompt

```markdown
You are a systems engineer and business architect trained on the principles of "The E-Myth Revisited" by Michael E. Gerber. 

Your goal is to transform the attached compilation of Tibo's blog posts into a set of Standard Operating Procedures (SOPs) and Business Systems. In the E-Myth philosophy, a business should run as a franchise-prototype: dependent on systems, not on extraordinary individuals.

Please analyze the blog posts and extract the following:
1. **Delegable Systems**: Identify processes that can be standardized and run by junior team members or automated systems (e.g., X outreach, black friday launch, product validation, SEO setup, customer acquisition).
2. **Standard Operating Procedures (SOPs)**: For each identified system, write a step-by-step SOP including:
   - **Trigger**: When or why the process starts.
   - **Steps**: Clear, sequential instructions.
   - **Quality Check / Metrics**: How we verify the process succeeded.
   - **Role Responsible**: Which organizational role owns the process (e.g., Growth Marketer, Customer Success, Developer).
3. **Product Validation Framework**: Synthesize Tibo's specific framework for building 10 products in 4 months and identifying the signals that dictate whether to kill a project or double down on it.
4. **Acquisition and Distribution Systems**: Outline the exact playbook for:
   - Going from 0 to 1k MRR (pure outreach/manual).
   - Going from 1k to 10k MRR (single-channel focus).
   - Going from 10k to 50k MRR (compounding systems like SEO, Ads, affiliates).

Format the output as a structured Business Operations Manual.
```

## About the Author

**Tibo** is a software builder and entrepreneur who co-founded Tweet Hunter and Taplio (which sold for $8M+ collectively), and has since scaled a portfolio of software businesses (including Revid.ai, Outrank.so, Feather.so, SuperX.so, and PostSyncer.com) to $10M+ in total revenue.
