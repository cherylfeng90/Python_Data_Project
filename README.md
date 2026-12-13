# Overview 

Welcome to my analysis of Job Postings focused on Data Analyst roles. I created this project to help aspiring Data Analysts, like myself focus on their job search and decide which skills to learn by examining how often those skills appear in postings and how much those jobs pay. 

The dataset was souced from [Luke Barousse's Python Course](https://www.youtube.com/watch?v=wUSDVGivd-8&t=726s) which contains detailed information on job titles, salaries, locations and required skills. Through a series of Python scripts, I explored questions such as the most demanded skills, salary trends, and the intersection of demand and salary in data analytics. 

# The Questions 

Below are the questions I want to answer in my project:

1. What are the skills most in demand for the top 3 most popular data roles?
2. How are in-demand skills trending for Data Analysts?
3. How well do jobs and skills pay for Data Analysts?
4. What are the optimal skills for Data Analysts to learn? (High Demand and High Paying)

# Tools I Used 

- **Python:** Allowed me to analyze the data and find critical insights. I utilized the following libraries:
   - **Pandas Library:** To analyze the data 
   - **Matplotlib Library:** To visualize the data
   - **Seaborn Library:** Helped me created more advanced visualizations
- **Jupyter Notebooks:** The tool I used to run my Python scripts which let me include my notes and analysis.
- **Visual Studio Code:** For executing my Python scripts
- **Git and GitHub:** For sharing my Python code and analysis


# The Analysis

## 1. What are the most demanded skills for the top 3 most popular data roles? 

To find the most in demand skills for the Top 3 most popular Data roles, I completed the following. I filtered out those positions by which were most popular, and got the top 5 skills from those three roles. This query highlights the highest job posting roles and their top skills. 

View my notebook with the detailed steps here: [2_Skill_Demand](3_Project/images/2_Skills_Demand.ipynb)


### Filtering the Data

```python
df_skills = df_US.explode('job_skills')
df_skills[['job_title_short', 'job_skills']]

df_skills_count = df_skills.groupby(['job_skills', 'job_title_short']).size()
df_skills_count = df_skills_count.reset_index(name='skill_count')
df_skills_count = df_skills_count.sort_values('skill_count', ascending=False)

df_skills_perc = pd.merge(df_skills_count, df_job_title_count, how='left', on='job_title_short')
df_skills_perc['skill_percent'] = (df_skills_perc['skill_count'] / df_skills_perc['jobs_total']) * 100

df_skills_perc[df_skills_perc['job_title_short'] == 'Data Analyst']
```

### Visualize Data 

```python
fig, ax = plt.subplots(len(job_titles), 1)


    for n, v in enumerate(df_plot['skill_percent']):
        ax[i].text(v + 1, n, f'{v:.0f}%', va='center', fontsize=11)
    if i != len(job_titles) - 1:
        ax[i].set_xticks([])

fig.suptitle('Most Mentioned Skills in U.S. Data Job Postings by the Top Data roles', fontsize=15)
fig.tight_layout(h_pad=0.5)
plt.show()
```

### Results

![Visualization of Top Skills for Data Nerds](3_Project/images/skill_demanded_all_data_roles.png)

### Insights 

- Python is a highly sought out skill for Data roles, but primarily Data Scientists (72%) and Data Engineers(65%). 
- SQL is the most consistent skill across roles. It appears in at least half of the postings for all three titles, ranging from 51% for Data Analysts to 72% for Data Scientists. 
- Data Engineers require more specialized skills such as: AWS, Azure, and Spark. The skills required for Data Analysts and Data Scientists are generally the same, mostly analytical, programming, and visualization tools. 


## 2. How are in-demand skills trending for Data Analysts?

I analyzed how demand for the top most-mentioned skills for Data Analyst Positions changed throughout 2023. I used a pivot table to count how many postings mentioned each skill by month, and then ranked the skills by their total mentions across the year. To account for the differences in posting volume from month to month, I divided each skill's monthly count by the total number of postings that month. I then plotted those percentages for the five highest-ranked skills to show how often employers mentioned each one over time. 

View my notebook with the detailed steps here: [3_Skills_Trend](3_Project/3_Skills_Trend.ipynb)

### Filtering Data

```python
# Creating the pivot table
df_DA_US_pivot = df_US_DA_explode.pivot_table(index='job_posted_month_no', columns='job_skills', aggfunc='size', fill_value=0)

#  Sorting by the total postings for each skill
df_DA_US_pivot.loc['Total'] = df_DA_US_pivot.sum()
df_DA_US_pivot = df_DA_US_pivot[df_DA_US_pivot.loc['Total'].sort_values(ascending=False).index] # sorting by the total job postings listing that skill 
df_DA_US_pivot = df_DA_US_pivot.drop('Total')

# Creating the dataframe for the percentage of each month's job postings that mention each skill 
df_DA_US_perc = df_DA_US_pivot.div(DA_totals/100, axis=0)
df_DA_US_perc = df_DA_US_perc.reset_index()
df_DA_US_perc['job_posted_month'] = df_DA_US_perc['job_posted_month_no'].apply(lambda x: pd.to_datetime(x, format='%m').strftime('%b'))
df_DA_US_perc = df_DA_US_perc.set_index('job_posted_month')
df_DA_US_perc = df_DA_US_perc.drop(columns='job_posted_month_no')
```

### Visualize Data 

```python
df_plot = df_DA_US_perc.iloc[:, :5]

sns.lineplot(data=df_plot, dashes=False, palette='tab10')
plt.title('Trending Top Skills for Data Analysts in the US')

from matplotlib.ticker import PercentFormatter
ax = plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))


offsets = {'tableau': 1, 'python': -1}
for i in range(5):
   skill = df_plot.columns[i]
   y = float(df_plot.iloc[-1, i]) + offsets.get(skill, 0)
   plt.text(11.2, y, skill, va='center')

```

### Results

![Trending Top Skills for Data Analysts](3_Project/images/skills_trend.png)
\
*Line chart visualizing the trend of top skills for Data Analysts in the US in 2023*


### Insights 

- SQL is the most-mentioned skill, appearing in about half of U.S. Data Analyst Postings, falling from 54% in January to 45% in November before edging up to 46% in December.
- Excel ranked second throughout the year. It fell from about 42% in January to 34% in November, then rebounded to 38% in December.  
- Tableau and Python ended the year at nearly the same percentage. Tableau started off the year slightly higher. And Python briefly overtook Tableau in the month of August. 
- All 5 top skills mentioned are consistent throughout 2023. SQL and Excel being at the top make them more sensible starting points for aspiring Data Analysts.


## How well do jobs and skills pay for Data Analysts?

View my notebook with the detailed steps here: [4_Salary_Analysis](3_Project/4_Salary_Analysis.ipynb)

### Visualize Data 
```python 
sns.boxplot(data=df_US_top6, x='salary_year_avg', y='job_title_short', order=job_order)

plt.xlabel('Yearly Salary ($USD)')                                     
plt.title('Salary Distribution in the US')
plt.ylabel('')

ax = plt.gca()
ax.xaxis.set_major_formatter(lambda x, i: f'${int(x/1000)}K')
plt.xlim(0, 600_000)
```

### Results 
![Salary Distribution of Top Data Roles](3_Project/images/salaries_dataroles.png)


### Insights 
- Data Scientist salaries varied the most across the middle half postings. Data Scientist also had the highest individual salary at nearly $600K. The median and Interquartile Range give job seekers a better benchmark for typical pay. 
- Senior Data Analyst postings had the tightest middle half salary range. The posted salaries were more concentrated around the median than those of the other roles shown. 
- Senior Data Analysts postings had a higher median salary than Data Analyst, but both fall under Data Scientist and Data Engineer. For Analyst considering career path, that makes engineering and data science worth exploring if pay is a priority.


## Highest Paid and Most Demanded Skills for Data Analysts

To visualize the top paying skills and the most in-demand skills for Data Analysts in the U.S., I created two separate dataframes. One shows the top 10 skills associated with the highest median salaries and the other shows the top 10 most frequently mentioned skills.

### Filtering Data
```python
df_DA_top_skills = df_US_DA.groupby('job_skills')['salary_year_avg'].agg(['count', 'median']).sort_values('count', ascending=False)
df_DA_top_skills = df_DA_top_skills.head(10).sort_values('median', ascending=False)

df_DA_top_pay = df_US_DA.groupby('job_skills')['salary_year_avg'].agg(['count', 'median']).sort_values('median', ascending=False)
df_DA_top_pay = df_DA_top_pay.head(10)
```

### Visualize Data
```python
fig, ax = plt.subplots(2,1)

# Setting Theme 
sns.set_theme(style='ticks')

# Seaborn 
sns.barplot(data=df_DA_top_pay, x='median', y=df_DA_top_pay.index, ax=ax[0], hue='median', palette='dark:b_r') # '_r' reverses the order of the colors 

ax[0].set_ylabel('')
ax[0].set_title('Top 10 Highest Paid Skills for Data Analysts')
ax[0].xaxis.set_major_formatter(lambda x, pos: f'${int(x/1000)}K')
ax[0].legend().set_visible(False)

sns.barplot(data=df_DA_top_skills, x='median', y=df_DA_top_skills.index, ax=ax[1], hue='median', palette='light:b')
ax[1].set_xlim(ax[0].get_xlim()) 
ax[1].set_ylabel('')
ax[1].set_xlabel('Median Salary ($USD)')
ax[1].set_title('Top 10 Highest In-Demand Skills for Data Analysts')
ax[1].legend().set_visible(False)
ax[1].xaxis.set_major_formatter(lambda x, pos: f'${int(x/1000)}K')

fig.tight_layout()
```

### Results 
![Top Paying Skills and Top In Demand Skills](3_Project/images/skills_salaries.png)

### Insights 
- The top 10 highest paying skills show that some postings involve software development, infrastructure, or machine learning. Which can further suggest that higher paying Data Analyst positions require more than reporting and dashboards. 
- In the highest in-demand skills, python, tableau, and r are at the top, suggesting that many data analyst positions require a good foundation of these skills. 
- The gap between the salaries of the two charts is substantial. The highest paying skills ranging from roughly $150K-$200K and the highest in-demand skills ranging from $80K-$100K. This shows that there is worth in mastering more specialized skills if pay is your priority. 

## 4. What are the most optimal skills to learn for Data Analysts?

To visualize the most optimal skills for Data Analysts in the U.S., I plotted the skill on their median salaries and percentages of mentions across job postings. I color-coded each point by skill category: programming, analyst tools, databases, or cloud. 

View my notebook with the detailed steps here: [5_Optimal_Skills](3_Project/5_Optimal_Skills.ipynb)

### Visualize Data 
```python 
sns.scatterplot(data=df_plot, x= 'skill_percent', y='median_salary', hue='technology')
sns.despine()
sns.set_theme(style='ticks')
texts = []

for i, txt in enumerate(df_DA_skills_high_demand.index):
    texts.append(plt.text(df_DA_skills_high_demand['skill_percent'].iloc[i], df_DA_skills_high_demand['median_salary'].iloc[i], txt))
                 

plt.xlabel('Percent of Data Analyst Jobs')
plt.ylabel('Median Yearly Salary ($USD)')
plt.title('Most Optimal Skill for Data Analysts in the U.S.')
```

### Results 
![Scatter Plot of Median Salaries and Percent of Jobs Associated with top skills for Data Analysts in the US](3_Project/images/skills_scatter.png)

### Insights 
- SQL ranks first in appearing in the most Data Analyst job postings(58%). Job seekers who have a mastery in this skill qualify for many roles. 
- Microsoft tools such as Excel, PowerPoint, and Word are in the bottom 50% of skills. Some are good supplementary skills to have, for example Excel appears in nearly 42% of job postings, second behind SQL.
- Python offers a strong combination of demand and pay. It appears in one third of job postings, with a median salary of nearly $98K. 


# What I learned 

Not only did I learn a great deal about python itself, but also the Job Market for data roles. From filtering and cleaning to prepare the data to be plotted, I learned different methods of grouping, aggregating and manipulating different objects. This project allowed me to play around with the Jobs Posting Dataset and create insightful and advanced visualizations. 

# Insights

1. January and August stood out for higher job posting activity, as shown in the earlier sections. Job seekers can use this pattern as a planning cue to update their resumes and portfolios ahead of busier months.
2. In most of my skill visualzitations, SQL, Python and Excel are usually leading the charts in demand and median salary. These skills are definitely the foundation of most Data Analyst roles, and are worth mastering. 
3. There are many changing demands in the job market, and keeping up with these changes is essential for job seekers to stay competitive for their career growth. 

# Challenges I faced 

1. Dealing with NA values, mostly in the salary columns. This was not a challenging step, but quite repetitive
2. Deciding on the best visualizations to use to represent complex datasets, and drawing compelling insights and how to explain them clearly
3. Choosing how to represent my visualizations, to allow for comparison and to give the audience a broad overview of the job market


# Conclusion 
The exploration into the data analyst job market has been very informative, highlighting the skills and trends that shape the evolving field. The insights that I have made help my understanding and other individuals looking to advance their career in data analytics. This project is a good foundation for future explorations and highlights the importance of continuous learning and adaptation in the field. 

