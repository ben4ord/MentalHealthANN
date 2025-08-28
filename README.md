<h1>Finding Mental Health Symptoms using a Artificial Neural Network</h1>
 I am using a Mental Disorder Dataset on Kaggle https://www.kaggle.com/datasets/baselbakeer/mental-disorders-dataset
This dataset contains a plethora of yes or no questions that people with mental disorders have answered. I hope to be able to classify someone’s mental disorder based on the data I have. My end goal is to have people answer these questions and see if they might need to go to the mental health expert.

<h1>Discoveries</h1>
Of the four models I tested (Decision Tree, Multi Logistic Regression, SVM, ANN), all performed very well at predicting which disorders people had. I believe this can be attributed to the fact that mental illnesses and disorders can often be identified by asking many questions and analyzing which responses align with the characteristics of specific disorders. I used every attribute in the dataset because each question can provide insight to a mental disorder or illness.

However, I don't believe my models should be used to actually diagnose someone, since mental disorders and illnesses can be present in many combinations. Some people may have no issues, while others may have multiple overlapping conditions.

I decided to go with an artificial neural network (ANN) because of its output format. Being able to see the confidence scores for each disorder could help someone uncover other potential issues they might not have considered. I also prefer not having an absolute diagnosis, because if the model is wrong, it could be misleading or even harmful. This is why I did not use the other models (Decision Tree, Multi Logistic Regression,SVM).

<h1>Conclusion</h1>
Having more data—especially complex data, such as allowing the disorder column to contain one or multiple disorders might be useful in classifying multiple issues. Access to personal health records, such as complete bodily measurements, crime history, and responses to more questions, would also be very helpful. While more data would make the problem more difficult, I believe it could lead to a more confident diagnoses.

I couldn't find a dataset that offered the best of both worlds. I ended up choosing one that lacked a "normal" disorder category but included many questions, rather than one that had a "normal" category but very few questions.

Is it unethical to have a machine diagnose someone? Probably. However, I believe individuals who are suffering and feel uncomfortable or unable to speak with a professional should have a way to get a basic sense of what might be going on. This could help them better understand their situation and potentially save money on treatment.
