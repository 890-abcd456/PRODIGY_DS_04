# PRODIGY_DS_04
In this task, I performed sentiment analysis and visualization using a derived approach on the Diabetes dataset. Health outcomes were mapped to sentiment categories, and visualizations were used to analyze sentiment patterns across different variables.
# Map Outcome to sentiment
df['Sentiment'] = df['Outcome'].map({
    0: 'Positive',
    1: 'Negative'
})

df[['Outcome', 'Sentiment']].head()
sentiment_counts = df['Sentiment'].value_counts()

plt.figure()
plt.bar(sentiment_counts.index, sentiment_counts.values)
plt.xlabel('Sentiment')
plt.ylabel('Count')
plt.title('Sentiment Distribution in Diabetes Dataset')
plt.show()

plt.figure()
plt.boxplot(
    [df[df['Sentiment']=='Positive']['Age'],
     df[df['Sentiment']=='Negative']['Age']],
    labels=['Positive', 'Negative']
)
plt.ylabel('Age')

plt.figure()
plt.boxplot(
    [df[df['Sentiment']=='Positive']['Glucose'],
     df[df['Sentiment']=='Negative']['Glucose']],
    labels=['Positive', 'Negative']
)
plt.ylabel('Glucose Level')
plt.title('Sentiment vs Glucose Level')
plt.show()

df.groupby('Sentiment').mean()[['Age','BMI','Glucose']]

plt.title('Sentiment vs Age')
plt.show()
