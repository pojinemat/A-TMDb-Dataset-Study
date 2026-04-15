# A-TMDb-Dataset-Study
**Title of Research: Analyzing Trends and Financial Performance in the Global Film Industry: A TMDb Dataset Study**

**Executive Summary:**

This research investigates key trends, financial patterns, and popularity factors in the global film industry using the TMDb 5000 Movie Dataset. Through comprehensive data cleaning, feature engineering, and multiple types of data analysis—including diagnostic, predictive, prescriptive, and inferential—this study explores how genre, budget, release year, and runtime impact a movie's financial success and audience reception. Key areas of focus include genre profitability, return on investment (ROI), production volume over time, and the potential to predict popularity based on measurable features. The insights derived from this research can help film producers, marketers, and investors make data-informed decisions about future projects.


**Objective:**

The main objective of this research is to analyze and interpret patterns in film production, popularity, and financial outcomes using the TMDb dataset. Specifically, the study aims to:

- Understand how genre and production budget affect profitability.
- Identify trends in movie production volume and financial success over time.
- Predict movie popularity using quantitative attributes.
- Recommend optimal production strategies to maximize return on investment.


**Data Science Questions:**

1. What genres have the highest average profit over time?

2. How has the number of movies produced changed over the decades?

3. Can we predict a movie's popularity based on its budget, runtime, and genres?

4. What is the return on investment trend across genres and time?

5. Given a target revenue, what is the ideal budget range across genres?

6. Is there a statistically significant difference in revenue between genres?

7. How does the runtime of movies correlate with popularity and profit?
  
8. Which combination of genre and budget leads to the highest ROI in the 2000s?


**Visualisation**


<img width="1014" height="547" alt="image" src="https://github.com/user-attachments/assets/1bc4f2c1-2a3e-401a-8df8-d6cc0608d995" />

The graph shows gradual increase of film production from 1920s to 1960s but a the graph spikes nearing the 1980s. This is due to the advanced technology and budget increase in films studios. More studios were established and thus more opportunities to make films. This consistent increase continues until near the end of 2010s. It could be caused by a number of factors:

1. The rise of streaming services - Streaming services like netflix has significantly impacted the production of films. More pre-planned films were scrapped and were made into a limited/long series instead.
2. Coronavirus outbreak near the end of 2019 - Many industries were halted due to the dangers of Covid-19. Studios were ordered to halt production and cinemas/theaters were out of service. Some of them even went bankrupt because of the virus oubtreak.
3. Competition from other media - The rise of story-driven video games, live sports and many other media forms has significantly impacted moviegoing resulting in less revenue. This means investments may not be effective causing studios to lose confidence.



<img width="648" height="455" alt="image" src="https://github.com/user-attachments/assets/83739eed-bc44-49cd-baf5-12bd4095b9c6" />

Based on the barplot, it is obvious that drama appears as the most popular genres among others. This is not a mind-blowing fact as we all know drama films don't require heavy visual effects, complex set pieces and difficult set designs. This means drama films needs lower budget to produce compared to genres like sci-fi, fantasy and action. But why does action remain popular despite the need for all the things I just said? The answer is simply because action films tend to be much more appealing and pleasing to the general audience. They are much more enjoyable compared to say, sci-fi for example, as the plot and writing is much easier to follow. The least popular genre amongst all of them appears to be fantasy. This is due to the poor reception of fantasy films in the late 90s. Although in the early 2000s, the fantasy genre gained much more popularities, they are still the least produced films in the last 30 years. Unlike sci-fi, fantasy requires entirely fictional visuals. This means the world they build has to be believable which makes it much more difficult to write, design and produce. Other than that, fantasies also are often adaptations of popular books/novels. This means they need to go through complicated legal procedures to acquire the rights to those titles. Sci-fi can still happen in the real world. Sometimes, they only need astounding visual effects to make the fiction part believable. 



<img width="648" height="455" alt="image" src="https://github.com/user-attachments/assets/0e2bee4a-b455-4020-a02e-f93bb867bdc2" />

Animation appears to be the most profitable genre amongst all others. This is mainly due to age restrictions set for genres like mystery, romance, thriller, comedy and action. This means children and adults alike can buy tickets to go watch whatever animation films were in the theaters. For fantasies, although they were mentioned as difficult to produce, if done right would spur a large amount of money. Franchises like Harry Potter and Lord of The Rings are popular examples of profitable and universally loved franchises. It also helps that fantasy films often are adaptations of already popular novels/books. This means they already have large fanbases that will be there on the day of release. Other than that, sales of toys, merchandises and commercials also helps their profit margin. Other than age restrictions, genres like thriller, romance and mystery tend to be the least profitable because they often are originally written and unrecognized stories. Mysteries and thrillers specifically can be risky genres. The fact is, most people aren't willing to spend money on something they aren't familiar with. Though, some of them would appear as classics later on, they would often bomb at the box-office meaning they would underperform in the box-office resulting in studios losing money.



<img width="575" height="455" alt="image" src="https://github.com/user-attachments/assets/27d288f3-8ac5-4dd1-960b-289ae2ef7162" />

As shown in the graph, films gained enormous popularity in the late 30s to early 40s. This is because the entire film industry transformed and “Hollywood” became synonymous with big studio pictures and became the standard for films around the world. The spiral decrease in between 40s and 60s were challenged by the rise of television. The late 1940s saw the initial growth of television as a popular entertainment medium. They were much more accessible and intriguing at the time. Othe than that, the post war era brought significant changes in lifestyles of the people. There was an increase in popularity again in the late 50s and that popularity remained steady until the mid 70s. This is due to the introduction of advanced technologies, new filmmaking techniques and new groundbreaking methods. It's not until the 2010s did we saw another surge of popularity in films again. Superhero films had brought something new into the industry making it such a popular genre and films exciting again.



<img width="1019" height="547" alt="image" src="https://github.com/user-attachments/assets/ae53a03d-0f11-4de0-a4d9-1d1bcf1cee87" />

The spiral increase in revenue near the late 30s were due to the introduction of "Hollywood" to America. This increase didn't last long as the TV had become popular and lives were changing. However, there was a steady increse in the revenue from the mid 60s until late 2010s. The revenue does stumble along the way as TV had also become increasingly more popular. Streaming services also played a big part in this as DVDs were sidelined for films to be released on streaming services. It impacted the revenue of some studios that were conventional and refused to adapt. There was also a proper increase in margin between revenue and budget along the years. This results in the stability of the film industry until it was challenged again in the 2020s because of the Covid-19. 



<img width="1159" height="624" alt="image" src="https://github.com/user-attachments/assets/99fec438-042c-40cb-817e-cd0630ea5f8b" />



**Conclusion:**

This research set out to investigate the relationships between films characteristics such as genre, budget, runtime, and release year, and their impact on popularity and financial performance using the TMDb movie dataset. Through systematic data cleaning and analysis, we answered eight data science questions using a combination of diagnostic, predictive, inferential, and prescriptive analysis methods. The results showed clear evidence that, genres like action, adventure, and animation consistently yield the highest average revenues and ROI.  film production has grown substantially since the 1990s, reflecting changes in global demand and technology. Budget and revenue are positively correlated, but excessive budgets do not guarantee success. Optimal ROI is often found in mid-budget films. Popularity is influenced by multiple factors, but is most predictable when genre, runtime, and budget are considered together. Inferential tests showed that differences in revenue across genres are statistically significant, confirming genre as a key determinant of financial performance. In conclusion, we found that a data-driven approach can offer meaningful insights into the film industry. Movie producers and stakeholders can leverage these findings to make more informed decisions around budget allocation, genre focus, and production strategy. The TMDb dataset provides sufficient historical evidence to support these conclusions, and future work can build on this foundation using more granular or real-time data sources. 


**References:**

1. Dellarocas, C., Gao, G., & Narayan, R. (2010). Prevision model and empirical test of box office results for sequels. Journal of Business Research. Advance online publication. https://doi.org/10.1007/s10824-014-9234-1
2. Dyl, S. (2024). Escapism, education, or entertainment: The motivations behind fantasy films consumption [Unpublished technical report]. LCC International University. https://doi.org/10.13140/RG.2.2.30348.12168
3. Reno, J., & Denham, B. E. (2017). Reinventing Hollywood’s Remnant Landscape. Film Quarterly, 71(2), 104–127. https://doi.org/10.1525/fq.2017.71.2.104
4. Cossar, H. (2009). The shape of new media: Screen space, aspect ratios, and digitextuality. Journal of Film and Video, 61(4), 3–16. https://doi.org/10.1353/jfv.0.0045

