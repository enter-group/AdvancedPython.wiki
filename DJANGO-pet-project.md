[Skip to content](https://github.com/micha-shepher/advtopics/wiki/DJANGO-pet-project/_edit#start-of-content)
Search or jump to…
[Pull requests](https://github.com/pulls)
[Issues](https://github.com/issues)
[Codespaces](https://github.com/codespaces)
[Marketplace](https://github.com/marketplace)
[Explore](https://github.com/explore)
 
@[micha-shepher](https://github.com/micha-shepher) 
micha-shepher
/
[advtopics](https://github.com/micha-shepher/advtopics)
Public
Cannot fork because you own this repository and are not a member of any organizations.
Code
Issues
Pull requests
Actions
Projects
Wiki
Security
Insights
Settings
Editing DJANGO pet project
DJANGO pet project
    
Edit mode: 
Markdown
# Pet project

In this project we want to create an webapp using the Django Frameworks and Django rest framework.

## Model

The model consists of the following tables:
1. Country - Fields:
   - name
   - abbreviation
   - flag
2. Region
   - name
3. GDP

The following rules apply:

1. Every country belongs to one region. For example, NL belongs to Europe.
2. For every year, a country has the following fields:
   - GDP
   - GDP(PPP)
   - Population
   - Since the population and GDP varies per year we need the table GDP to have the following fields:
3. Fields GDP
   - Country
   - Year
   - Population
   - GDP
   - GDP(PPP)

In the exercise, you have to 
1. build the Django ORM database
2. populate it by scraping the GDP site [datahub.io](https://datahub.io/core/gdp)
   - write a scraper script using Beautiful Soup and get both GDP per year and population per year for each country.
   - write a populate script to fill the scraped values into your model
3. Add a rest API to your model and test it manually. Check some of the values against what you see in the original site.
4. Add a form to your application, which produces graph of the indicator (GDP, GDP(PPP), GDP per Capita, GDP(PPP) per Capita) for a selection of years. For examples:
   - Country = USA, years = 2000-2020, GDP per Capita, Bar Chart
   - Country = NL, years = 2008-2016, GDP, line chart
5. Extend your graphing capability to comparison of several countries in the same graph. For example,
   - Countries = NL, DE, GB, BE
   - Year = 2020
   - Indicator = GDP per Capita
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
Styling with Markdown is supported
Edit message
Write a small message here explaining this change. (Optional)
Footer
© 2023 GitHub, Inc.
Footer navigation
Terms
Privacy
Security
Status
Docs
Contact GitHub
Pricing
API
Training
Blog
About
Editing DJANGO pet project · micha-shepher/advtopics [Wiki](https://github.com/micha-shepher/advtopics/wiki)