Welcome to the vector-born-diseases wiki!

`SUMMARY`

Vector-borne diseases cause more than 700,000 deaths annually, and account for more than 17% of all infectious diseases. In today’s pandemic-ridden society, disease prevention and control has become all the more prevalent. However, while the threat of disease has increased in recent years, technologies’ preventive measures have also developed in equal measure. Contact tracing, telemedicine, face detection for the unmasked, all of these help reduce infection rates. 
Covid-19 is not the first time there has been a pandemic outbreak, nor will it be the last. According to WHO, there was an estimated 229 million cases of malaria worldwide. Malaria is carried by the female Anopheles mosquito, which transmits the virus (aka the vector) to humans by biting them. Malaria is not the only source of vector-borne diseases, unfortunately. Other diseases include the Aedes mosquito which carries the Zika virus, ticks which carry Lyme disease, and fleas, which caused the infamous Bubonic Plague.
My project aims to use image recognition through Neural Networks to correctly identify harmful insects that may carry disease. While researching for the project, I noticed that the majority of the death rates of VBDs were in the Developing World. As many people would be unable to access or afford proper medical care, I hope that the population would be able to correctly identify whether the insect was a carrier or not based on its image, thereby causing reason for possible caution. Another potential application (such as in mosquito alert for aedes mosquitos) would be to use crowdsourcing and mobile applications to build a live map of vector carriers, thus raising community awareness of areas of possible concern, containing a reporting system of bites, vector carriers, and breeding sites.

`INTRODUCTION`

I came up with the abstract for this project due to family members who suffered from vector-borne illnesses. Although my mother and grandmother were fortunate enough to afford appropriate healthcare, this was not the case for the majority of the population where they lived. I thought that it might be an interesting subject to pursue through the field of computer vision, and eventually decided to follow through with the project due to the significant impact infectious diseases has had on the world in the past years. I hope that this project will help the general population with disease control, to reduce the chances of an outbreak of a disease carried by insects or other animals. As the pandemic has influenced the general population negatively in multiple areas, such as mortality rates and mental health, all the way to education, I considered it a relevant and potentially useful topic to study. 
I hoped to use artificial intelligence (more specifically, neural networks) to identify if an insect in a picture was a vector carrier. There has been previous research in the field, however, this has only been used to identify the aedes mosquito. This app is called Mosquito Alert. 

Another project was the detection of the aedes mosquito through audio classification. The data used to train the network was the audio of the wingbeats of the aedes mosquito, and used a spectrogram to ‘represent the mosquito wingbeat frequency over time visually’. (Detecting Aedes Aegypti Mosquitoes through Audio Classification with Convolutional Neural Networks).This model achieved an accuracy of 97%.

_'The incidence of mosquito-borne diseases is significant in under-developed regions, mostly due to the lack of resources to implement aggressive control measurements against mosquito proliferation. A potential strategy to raise community awareness regarding mosquito proliferation is building a live map of mosquito incidences using smartphone apps and crowdsourcing.'_
-Marcelo Schreiber Fernandes, Weverton Cordeiro, Mariana Recamonde-Mendoza 

PICAT is an integrated platform that controls viruses in Catalonia; they use data such as geolocation data to predict cases using simulations and other visualization tools.
I hope that my project will build upon this by adding various different species of mosquitos such  as the culex or anopheles, as well as other genera such as ticks or flies. 

`GENERA OF VECTOR-BORNE DISEASES`

In this section I will be outlining the different types of genus of disease carriers that will be included in my image recognition software. 

**Aedes Mosquito**

Image recognition for Aedes is possible due to its distinctive black and white markings on their bodies and legs, earning it the alias ‘Tiger mosquito’. Aedes species I included in model training are as follows:

•	Albopictus, which carries yellow fever, dengue fever, chikungunya, among other viral 
        pathogens
•	Africanus,, vector of yellow fever, dengue virus, West Nile Virus, Rift Valley fever 
        virus, Zika virus.
•	Japonicas, vector of West Nile virus, Japanese and St. Louis encephalitis
•	Polynesiensis, vector of dengue, Ross River virus, and lymphatic filariasis
•	Taeniorhynchus, vector of encephalitic viruses, and transmits Dirofilaria immits
•	Aegypti, vector of yellow fever, dengue fever, chikungunya, Zika fever, and Mayaro, 
        among other diseases.
•	Various species of ochlerotatus were also included, another vector of disease, as a 
        previous subgenera of aedes that was reclassified to a genera of its own, to improve 
        the dataset’s number

Symptoms of yellow fever include fever, headache, jaundice, muscle pain, nausea, vomiting and fatigue. Although only a finite proportion of patients infected develop severe symptoms, approximately half of those die within 7-10 days. Epidemics occur in heavily populated areas with  low vaccination rates, the Aedes transmitting the virus from person to person.

**Anopheles Mosquito**

While the Aedes mosquito had distinctive tiger-like stripes, the anopheles mosquito has less defining characteristics, thereby making it harder to identify using image recognition. Note its thin, long legs, large wings, and brown-striped body. When not engorged, the abdomen appears slim. Over 100 species of the genus Anopheles out of 350 can transmit Plasmodium, which can cause malaria, but only approximately 35 commonly transmit Plasmodium. Due to lack of data availability, I was only able to train my model on the 14 species below. Anopheles species I used for model training are as follows:
•	Albimanus
•	Barberi, although this is not considered an important vector of malaria in the wild.
•	Crucians, possible vector of malaria
•	Darlingi
•	Dirus
•	Freeborni
•	Funestus
•	Gamiae, also transmits Wuchereria bancrofti, which causes Lymphatic filariasis
•	Introlatus, carries a non-human primate malaria, Plasmodium cynomolgi
•	Latens
•	Punctipennis
•	Quadrimacullatus
•	Stephensi
•	Subpictus also carries a wide range of other diseases, such as encephalitis, West Nile 
        virus

In 2019, it is estimated that 229 million people were infected with malaria, with 409,000 deaths. Infected experience fever, chills, headache, nausea, vomiting, diarrhoea, etc.

**Tick**

Ticks are responsible for the spread of Lyme disease. Unlike the rest of the vectors mentioned, ticks are arachnids, not insects. Only certain species of tick transmit Lyme disease. To transmit Lyme disease, the tick must be attached for more than 24 hours in most cases. The ticks that I trained my model on are as follows:

•	Dermacentor Variabilis, vector of the bacteria that causes Rickettsia rickettsia, 
        Tularemia, Ehrlichia, Anaplasma, and tick paralysis
•	Ixodes Pacificus, vector of Lyme disease, Borrelia miyamotoi, babesiosis, 
        echrlichiosis, and human granulocytic
•	Ixodes Scapularis, vector of Borrelia burgdorferi (agent of Lyme disease), Borrelia 
        mayonii (causes a Lyme-like illness), Borrelia miyamototi and Borrelia hermsii (cause 
        relapsing fever Borreliosis, Ehrlichia muris, Babesia microti, multiple species of 
        Rickettsia, deer tick virus, and Powassan virus.
•	Dermacentor Andersoni, vector of Colorado tick fever, Rickettsia rickettsia, Q fever, 
        and tularemia. Can also cause tick paralysis.
•	Ambylomma Americanum, vector of monocytotropic ehrlichiosis, Ehrlichiosis, 
        Rickettsiosis, Rocky Mountain spotted fever, Tularemia, Heartland virus, Bourbon virus, 
        Q fever and tick paralysis, and Borrelia lonestari, which causes Southern tick- 
        associated rash illness similar to Lyme.
•	Ixodes Cookei, vector of Powassan virus disease
•	Amblyomma Maculatum, vector of Rickettsiosis, heartwater, Leptospirosis, as well as 
        their saliva causing tick paralysis
•	Rhipicephalus Sangunineus, vector of various types of Rickettsioses
•	Dermacentor Occidentalis, vector of Rocky Mountain spotted fever, Colorado tick fever 
        virus, bacterium that causes Tularemia, as well as various Rickettsia
•	Argasidae, family of soft ticks, vector of Borrelia hermsii and Borrelia turicatae

The bacterium Borrelia burgdorferri, is the vector for Lyme disease. It can be transmitted through the bites of infected ticks. 

**Culex Mosquito**

The Culex mosquito is capable of transmitting a variety of diseases such as malaria, filariasis, and the West Nile virus. Like the anopheles mosquito, it has a brown-striped abdomen. However, to differentiate the two in image recognition, one must consider the length of the maxillary palps, which should be shorter than the proboscis, compared to anopheles, which have palps as long as the proboscis. Anopheline mosquitos have spotted wings, whereas the culex have clear wings. 

**Lice**

Only the body louse (Pediculus humanus) is known to be a vector of disease. They are vectors of epidemic typhus, trench fever and epidemic relapsing fever. Due to lack of data availability at present, the neural network was trained on many different species of louse, not limited to Pediculus humanus, the vector carrier. The case rates have dropped in the recent century (save for outbreaks in sub-Saharan Africa), but still has a 30-70% mortality rate.

**Flea**

Vector of the infamous Bubonic Plague, this parasite prefers animal hosts but will bite humans when animals are unavailable. Adult fleas find hosts by detecting body heat, movement, the vibrations caused by movement, and breathing. Fleas transmit bacteria that cause disease primarily through the processes of feeding on hosts or through faecal contamination, when infected flea faeces are scratched into an open wound. Following human diseases that can be spread by fleas include:

•	Plague, transmitted by oriental rat flea and ground squirrel rat fleas
•	Flea-borne typhus, transmitted to people by infected cat fleas, infected oriental rat 
        fleas, or their faeces
•	Cat scratch disease, transmitted to humans from a cat that has been infected by the 
        Ctenocephalides felis flea, or  through flea fa eces
•	Fleas also carry tapeworms

**Triatominae**

Commonly known as kissing bugs, these bugs feed on vertebrate blood. All triatomine species are potential vectors of the Changas disease parasite Trypanosoma cruzi. Their bites can cause anaphylaxis in humans. 

`HUMAN INTERACTION WITH VECTORS`

A diagram explaining the transfer of vectors through mosquitos
In all cases of the spread of diseases, the bite is the essential part of transmission of a vector from a host to carrier, and from a carrier to host. If neither the carrier or host are infected, the disease is not transmitted in any way, and only blood and saliva are exchanged. This is a completely different story when the human is infected- then the pathogen can be transferred to the carrier, and, in a few days, the infectious mosquito can transfer the vector by biting another person through its saliva. 

`UNDERFITTING AND OVERFITTING`

One problem in my neural network that I immediately identified before even beginning to program was underfitting. Underfitting is a problem associated with the neural network failing to capture the complexity of the data resulting in poor training testing and poor unseen data testing. With little data in the majority of the insect genera, I found it difficult to keep bias at a minimum and have a high variance in the dataset. So, I decided to increase my dataset through image augmentations. Although this solution is not ideal, as it is essentially variations of the already given images, it was the best solution with the dataset I mined, as it would be near impossible to create a larger dataset of images due to the specific nature of data required. Attempts were made at finding datasets of vector carriers, however, none seemed to be available, or even had been created before. I hope to improve this flaw in the system by using the data collected from the use of the neural network to train the neural network, thus improving its accuracy. 
 
The opposite of underfitting is overfitting, occurring due to overtraining and poor optimization. Fortunately this did not pose any difficulty during the training of the neural network.

`APPLICATIONS IN SOCIETY`

My hope is that the general population will be able to use my program to correctly identify harmful insects from the helpful ones. 

_'Every year there are more than 700,000 deaths from diseases such as malaria, dengue, schistosomiasis, human African trypanosomiasis, leishmaniasis, Chagas disease, yellow fever, Japanese encephalitis and onchocerciasis. '_
-World Health Organisation

Unfortunately, the burden of these diseases is disproportionately skewed across the poorest populations. This results in an exhausted healthcare system, which in turn results in larger outbreaks. My aim is to use my neural network to aid in the diagnosing process for vector carriers to realize clusters of harmful insects without prior knowledge, increasing public awareness,  as well as discovering if one were at risk for infection of a vector carrier. This could hopefully reduce the rates of infection while reducing the burden on the healthcare system. As the disproportional spread of vector carriers is targeted towards developing countries, the use of open source programs will help reduce the cost of disease identification. 
Although genetically modified sterile Aedes aegypti mosquitos are being released in the US to gradually render the genus extinct, the ecosystem and food chain would suffer if all such insects were to be exterminated, as the balance of the food chain would be disrupted.
For example, insects are responsible for decomposing waste, pollinating plants, and even pest control (even the triatoma that is a vector for changas is also responsible for pest control). Although it would be impossible for humanity to survive without the insect population, there is still an ingrained disgust in the general population concerning insects, despite the countless benefits they provide. I hope that by identifying vector carriers, people will be able to differentiate between the dangerous and safe insects so that the insect population will not plummet any further and cause more damage to the ecosystem. 

According to the National Geographic, 40 percent of the insect population are in decline and could die out in the following decades. This is largely due to habitat changes, climate change, and the use of chemicals such as pesticides, insecticides, and herbicides. Even insecticides themselves cause irreparable damage to the non-targeted species. Although the population of today may see little benefit on saving such creatures, the food chain is largely dependent on them, as they serve as the base- and if the base of the food chain declines, then so does the other species. They also are responsible for plant pollination- and crops that produce more than 1/3 of the world’s food supply. Finally, insects are decomposers that are responsible for waste disposal and nutrient cycling. Therefore, the need for correctly identifying vector carriers is more urgent than ever. With the use of computer vision, this process will be significantly simplified through ease of use. 

Why I think that it is vital to create alternative and cost-effective diagnoses aids is simple: with nearly half the global population having limited to no access to key tests and services for diagnosing common diseases (Lancet Commission on Diagnostics), the diagnostic gap is not significantly decreasing, despite the leaps and bounds made in the diagnostic process (such as pathology tests, etc.). My aim is to help alert the bottom half of the population with insufficient healthcare, to help give pre-emptive warning of disease, or in the worst case scenario, discover if they are at risk of infection.

I hope that this neural network could possibly be utilised in the tracking of vector transmission and vector identification, to help monitor disease and to alert the population of potential outbreaks and clusters. This would operate by the general population testing various This would potentially increase awareness of vector transmissions in the general population (particularly in the developing world) and alert the government of where healthcare action is needed ahead of an epidemic.

Although it may seem contradictory to assume the majority of the developing world population to have access to services to be used in said tracking, according to the UN ‘… there are 650 million mobile users in Africa, surpassing the number in the United States or Europe. In some African countries more people have access to a mobile phone than to clean water, a bank account or electricity.’ Therefore, it can be assumed that a high enough percentage of the population would have access to services that would enable them to utilize the neural network, thereby making it possible to track the vector clusters using geolocation.

`SOURCES OF ERROR`

One concern of the neural network would be an increase in percentage error while applying the model to real-life situations. As all of the images used during training of the neural network were mined from the web, a concern of mine would be the network failing to correctly identify the vector carrier in everyday situations, i.e. in imperfect lighting, unclear focus, moving vector carrier, multiple objects in the image, etc. A way to combat this would be to deploy the model prematurely and to use the identifying pictures sent in by the users in imperfect situations in the model training itself. A solution for multiple objects in the picture is simple; use the pretrained weights and dataset on ImageNet and, using bounding boxes, identify what the other objects in the picture are. 

`REFERENCES`
	
1.	_Stanford CS230: Deep Learning | Autumn 2018 _
_Introduction to Convolutional Neural Networks for Visual Recognition _
I used the following lectures to familiarize myself with deep learning, and to get an idea on how to create a convolutional neural network.

2.	_MIT_
I referred to various websites of MIT throughout writing my project report

3.	_Towards Datascience_
For information on deep learning, particularly on theory.

4.	_Gereziher Adhane et al, A Deep Convolutional Neural Network for Classification of 
        Aedes Albopictus Mosquitoes_
        _Detecting Aedes Aegypti Mosquitoes through Audio Classification with Convolutional 
        Neural Networks _
Here I analysed the previous research of various computer scientists, to continue on with vector identification of various genera of insects

5.	_Vector-borne diseases (who.int)_
_Centers for Disease Control and Prevention (cdc.gov)_
_Lymedisease.org _
_Lancet Commission on Diagnostics_
These websites helped me gain an understanding of vector-borne diseases, as well as their carriers. 

6.	_ImageNet_
For possible application of the dataset and pretrained weights to identify excess objects in the computer 

7.	_Scrapy _
I used the scrapy python library and documentation to data mine images to be used to train the neural network

8.	_Tensorflow_
This is the library I used for writing the code for the neural network in Python. I also used the documentation to understand how the library operates.

9.	_Python 3.10.0 documentation_
I referred to the official documentation throughout  the writing of my code.

10.	_National Geographic _
I researched various insects here, as well as how the population interacts and effects them, and the reason for their rapid decline

11.	Algorithms used 
a)	Early stopping
b)	ResNet
c)	Adam optimiser 

12.	_Images_
The following image credits are due:
a)	The Guardian
b)	towardsdatascience.com
c)	vetenaryparasitology.com
d)	thevetsociety.com
e)	childrenshospital.org
f)	Wikipedia
g)	BioMedic Central
h)	Thepestcontrolauthority.com
i)	World Health Organisation
j)	blog.contactpoint.com.au
k)	towardsdatascience.com
l)	mosquitoalert.com
m)	rileynwong.com

_Debugging_
Thank you to Andrew Burgess (TCD Computational Physics) for assistance in debugging of code 
Proofreading

Thank you to Ms. Breen and Mr. O’Braonain at Wesley College, Dublin for proofreading the PowerPoint and report.

_Image Augmentation Libraries_
The following libraries and documentation of said libraries were referred to throughout the project:
•	os – system management
•	random
•	skipy – image editing
•	PIL – image editing
•	Glob – file recursion

_Data miner Libraries_
The following libraries and documentation of said libraries were referred to throughout the project:
•	Numpy
•	Scrapy
•	random

_Deep Learning Libraries_
The following libraries and documentation of said libraries were referred to throughout the project:
•	os
•	sys
•	cv2
•	numpy
•	copy
•	PIL 
•	Keras
•	Tensorflow
•	random
•	datetime
•	shutil




