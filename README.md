# Digital Platforms Overview

## DAX Expert Assistant App

An interactive web application that provides optimized DAX solutions in a structured, step-by-step format for data professionals working with Power BI and other business intelligence tools.

### Overview

This project is a DAX Expert Assistant - an interactive tool that helps users get optimized DAX solutions with clear explanations, alternative approaches, and best practices.

### Core Features

- **Input area** where users can type their DAX questions or requirements
- **Structured response display** that shows:
  - Step-by-step breakdown of the problem
  - Clear explanations for each step
  - Optimized DAX code with syntax highlighting
  - Alternative approaches section
  - Optimization tips and best practices
- **Clean, professional interface** suitable for data professionals
- **Copy-to-clipboard functionality** for easy code copying
- **Example prompts** to help users get started

### Design Approach

- Modern, clean layout with a split-screen design (input on left, results on right)
- Syntax highlighting for DAX code blocks
- Professional color scheme (blues/purples typical of BI tools)
- Responsive design that works on different screen sizes
- Clear visual separation between different sections (steps, alternatives, tips)

### Technical Implementation

- Uses Claude AI to generate the DAX solutions
- Real-time response generation
- Markdown-style formatting for code blocks
- Interactive elements for better UX

### Response Format

When given a DAX question or requirement, the assistant provides:

1. **Break down the problem** into logical steps
2. **Provide clear explanations** for each step
3. **Write optimized DAX code** with proper formatting
4. **Include alternative approaches** when relevant
5. **Add optimization tips and best practices**

### Example Use Case: Year-over-Year Growth Percentage

**Step 1: Calculate Current Year Value**
First, get the total value for the current year in context.
```dax
Current Year Sales = SUM(Sales[Amount])
```

**Step 2: Calculate Previous Year Value**
Use SAMEPERIODLASTYEAR to shift the context back one year.
```dax
Previous Year Sales = CALCULATE(
    SUM(Sales[Amount]),
    SAMEPERIODLASTYEAR(Calendar[Date])
)
```

**Step 3: Calculate YoY Growth Percentage**
Combine both values with error handling for division by zero.
```dax
YoY Growth % = 
VAR CurrentYear = SUM(Sales[Amount])
VAR PreviousYear = CALCULATE(
    SUM(Sales[Amount]),
    SAMEPERIODLASTYEAR(Calendar[Date])
)
RETURN
    DIVIDE(
        CurrentYear - PreviousYear,
        PreviousYear
    ) * 100
```

### Alternative Approaches

- **Using DATEADD function**: Replace SAMEPERIODLASTYEAR with `DATEADD(Calendar[Date], -1, YEAR)` for more flexibility with fiscal years
- **Rolling 12-month comparison**: Use `DATESINPERIOD` to compare trailing 12 months instead of calendar years
- **Multiple time intelligence**: Create separate measures for different time comparisons (QoQ, MoM) using similar logic

### Optimization Tips

- Use VAR statements to avoid recalculating the same expressions multiple times
- Ensure your date table is properly marked as a date table using CALENDARAUTO() or manual date table setup
- Consider using DIVIDE() instead of manual division to handle zero denominators gracefully
- For large datasets, consider using SUMMARIZE or ADDCOLUMNS for better performance
- Test performance with HASONEVALUE() if you need the measure to work differently at different aggregation levels

### How to Use

1. Type your DAX question in the left panel (or click an example prompt)
2. Click "Get DAX Solution"
3. View the structured response with steps, code, alternatives, and optimization tips
4. Use the "Copy All" button to copy the entire solution

### Example Prompts

- Calculate Profit Margin % by Product or Category
- Create a Year-over-Year growth percentage measure
- Calculate running total with date filters
- Find top 3 customers by sales with ties

---

*Powered by Claude AI for generating optimized DAX solutions*
