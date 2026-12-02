 # Content Taxonomy 3.2 Guidelines with Descriptions
 
## Summary
The Content Taxonomy 3.2 Guidelines and Descriptions was created to improve LLM learning and readability of the Content Taxonomy. A taxonomy tells you what the categories are, but rarely tells you where one category ends and another begins, or when a passing mention is not enough to justify a tag.

For each Tier 1 category, the descriptions provide:

- **What the category covers**, including its subcategories.
- **What should be tagged**, with specific criteria. For example, Automotive requires detailed coverage of vehicles rather than a single mention of a make or model.
- **What should not be tagged**, which is where most disagreement between classifiers (human or machine) happens. A fleeting mention of a bar in a story is not Attractions. An abandoned or closed venue is not Attractions.
- **LLM Examples** showing a passage, the resulting category, and the reasoning. Examples were gathered from several LLMs so the set reflects varied phrasing rather than one model’s style.

The descriptions serve two audiences:

- **Humans**. Publishers, ad tech vendors, and verification partners get a clearer shared reference and fewer disputes over edge cases.
- **Models**. The structure (definition, inclusion rules, exclusion rules, examples) works as prompt context or as material for evaluation and fine-tuning. It should improve consistency when LLMs apply the taxonomy at scale.

## Table of Contents

- [Attractions](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#attractions)
- [Automotive](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#automotive)
- [Books and Literature](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#books-and-literature)
- [Business and Finance](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#business-and-finance)
- [Careers](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#careers)
- [Crime](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#crime)
- [Disasters](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#disasters)
- [Education](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#education)
- [Entertainment](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#entertainment)
- [Events](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#events)
- [Family and Relationships](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#family-and-relationships)
- [Fine Art](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#fine-art)
- [Food & Drink](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#food--drink)
- [Genres](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#genres)
- [Healthy Living](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#healthy-living)
- [Hobbies & Interests](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#hobbies--interests)
- [Holidays](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#holidays)
- [Home & Garden](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#home--garden)
- [Law](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#law)
- [Medical Health](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#medical-health)
- [Music](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#music-sub-category-under-enterainment)
- [Personal Celebrations & Life Events](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#personal-celebrations--life-events)
- [Personal Finance](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#personal-finance)
- [Pets](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#pets)
- [Politics](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#politics)
- [Pop Culture](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#pop-culture)
- [Real Estate](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#real-estate)
- [Religion & Spirituality](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#religion--spirituality)
- [Science](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#science)
- [Sensitive Topics](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#sensitive-topics)
- [Shopping](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#shopping)
- [Sports](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#sports)
- [Style & Fashion](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#style--fashion)
- [Technology & Computing](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#technology--computing)
- [Travel](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#travel)
- [Video Gaming](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#video-gaming)
- [War and Conflicts](https://github.com/InteractiveAdvertisingBureau/Taxonomies/blob/katieshell-patch-3/Content%20Taxonomies/Content%203.2%20Taxonomy%20Descriptions.md#war-and-conflict)


## Attractions

|Attractions|
|---|
|Amusement and Theme Parks|
|Bars & Restaurants|
|Casinos & Gambling|
|Historic Site and Landmark Tours|
|Libraries|
|Malls & Shopping Centers|
|Museums & Galleries|
|Nightclubs|
|Outdoor Attractions|
|Parks|
|Theater Venues|
|Zoos & Aquariums|
|Educational Attractions|
 
 ### What should be tagged as ‘Attractions’?

- A description of an actual place, i.e., not a fictional instance (ex. Mordor) of the above examples
- A description of doing some activities at a specific place
- A description of a city/country which mentions various attractions, i.e., belonging to any of the subcategories

### What should NOT be tagged as ‘Attractions’?

- Fleeting mentions of the Attraction
- E.g., “On the way home we stopped at a bar and only got home at 2:30am.”
- Abandoned or closed Attractions
- The Attraction should still be active and operating as one of the listed types of Attractions

### CORRECT EXAMPLES

"A theme park’s new water ride opened to massive crowds this summer, replacing an older log-flume attraction. Visitors praised the immersive theming and shorter-than-expected wait times." **LLM 1**

“Top things to do at a theme park, including rides, dining, and ticket tips.” **LLM 2**

"The city zoo features an expansive safari experience where visitors can take open-air truck tours across a 1,800-acre savanna to see rhinos and giraffes up close." **LLM 3**

“The zoo features over 3,500 animals and recently opened a new rainforest habitat.” **LLM 4**

“We spent the afternoon touring the art museum and the park next to it.” **LLM 5**

## Automotive

|Automotive|
|---|
|Auto Body Styles|
|Commercial Trucks|
|Convertible|
|Coupe|
|Crossover|
|Hatchback|
|Microcar|
|Minivan|
|Off-Road Vehicles|
|Pickup Trucks|
|Sedan|
|Station Wagon|
|SUV|
|Van|
|Auto Buying and Selling|
|Auto Insurance|
|Auto Parts|
|Auto Recalls|
|Auto Rentals|
|Auto Repair|
|Auto Safety|
|Auto Shows|
|Auto Technology|
|Auto Infotainment Technologies|
|Auto Navigation Systems|
|Auto Safety Technologies|
|Auto Type|
|Budget Cars|
|Certified Pre-Owned Cars|
|Classic Cars|
|Concept Cars|
|Vehicle Cleaning|
|Electric Vehicles|
|Hybrid Vehicles|
|Boats|
|ATVs|
|Trailer/ Camping Vehicles|
|Snow Mobiles|
 
### What should be tagged as ‘Automotive’?

- A text covering any of the listed categories in detail.
- If the mode of transportation is not listed as a category, but goes into detail of the specs of the vehicle, then it should be ‘Automotive’
- This includes buses, trains and other wheel-based modes of transportation for larger groups of people
- This includes water and air based vehicles
- This includes construction and work vehicles
- This includes taxis/uber/lyft
- Descriptions or discussions of engines and other vehicle body parts, even if they are not part of a car or if the location of the engine is not clearly mentioned in the text, e.g., a description of a commercial jet engine.
- Descriptions of Auto racing are only considered ‘Automotive’, if they go into the specs of the race car.
- Texts covering laws about driving/new car tech should only be considered, if it goes into detail about the law affects Auto Tech, Auto recalls or the like

### What should NOT be tagged as ‘Automotive’?

- A single mention of a car or make/model name or company which this vehicle belongs to E.g. “I drive my Ford for Lyft.”

### CORRECT EXAMPLES

"The new electric car comes with a 131 kWh extended-range battery, producing greater horsepower and offering a higher range on a single charge." **LLM 1**

“A review of a popular pickup trucks towing capacity, engine specs, and fuel efficiency.” **LLM 2**

"The new electric SUV comes standard with an advanced infotainment stack, an updated battery pack boasting a 300-mile range, and an active safety suite utilizing 11 cameras." **LLM 3**

“The latest SUV uses a 2.4‑liter turbo‑hybrid engine producing 326 hp.” **LLM 4**

“The article compares hybrid drivetrain specs and battery range.” **LLM 5**

## Books and Literature

|Books and Literature|
|---|
|Art and Photography|
|Comics and Graphic Novels|
|Fiction|
|Poetry|
|Non-Fiction|
|Audiobooks|
|e-books|
|Reference literature|
|Biographies and Autobiographies|
 
### What should be tagged as ‘Books and Literature’?

- Excerpts from books/novels, poems etc.
- All Bible quotes or citations should be tagged as both Book and Literature and Religion & Spirituality
- Discussion of any type of book, this includes
    - comic books
    - Novels
    - Board books or picture books for toddlers and babies
    - Religious scripts/books
    - Audiobooks
    - Textbooks/Workbooks for school or university
    - Popular science books
    - Self help books
- Discussions about books and literary characters, as long as it goes into detail of the book or the character and how it relates to the other characters
- Texts talking about how reading is their hobby, expressing excitement about a specific book or reading as a whole, how it impacts their life etc.
- Discussion of a particular writing style or work of an author

### What should NOT be tagged as ‘Books and Literature’?

- Single mentions of literary characters, such as Hamlet, Harry Potter or Nancy Drew.
- Activity books
- Puzzles (e.g. Sudoku)
- Brain teasers
- Coloring books
- Word searches

### CORRECT EXAMPLES

"In this literary novel, the narrator is an artificial companion who observes human behavior with meticulous precision, making the reader question what constitutes genuine emotion." **LLM 1**

“An analysis of themes in a classic coming-of-age novel and how its lawyer character represents moral courage.” **LLM 2**

"In this detailed analysis of a science fiction author’s writing style, we examine how the young protagonist’s development subverts the classic hero’s journey." **LLM 3**

"In a classic novel, the author uses symbolism.” **LLM 4**

“The review analyzes character development in the novel and quotes a passage.” **LLM 5**

## Business and Finance

|Business and Finance|
|---|
|Business Accounting & Finance|
|Business Administration|
|Business Banking & Finance|
|Angel Investment|
|Bankruptcy|
|Business Loans|
|Debt Factoring & Invoice Discounting|
|Mergers and Acquisitions|
|Private Equity|
|Sale & Lease Back|
|Venture Capital|
|Business I.T.|
|Business Operations|
|Business Utilities|
|Consumer Issues|
|Recalls|
|Executive Leadership & Management|
|Government Business|
|Green Solutions|
|Human Resources|
|Large Business|
|Logistics|
|Marketing and Advertising|
|Sales|
|Small and Medium-sized Business|
|Startups|
|Economy|
|Commodities|
|Currencies|
|Financial Crisis|
|Family owned / operated|
 
### What should be tagged as ‘Business and Finance’?

- If the text discusses any of the subcategories in some detail applies.
- A text about a company or its products and how those products relate to the company as a whole.
- This includes a company's own PR or branding
- It should be mostly objective, NOT an editorial or opinion piece
- This includes:
    - The business of an independent contractor
    - The business of gig or seasonal workers
- Descriptions of actions taken by company in pursuit of growth or profit
- Descriptions about macroeconomic trends for interest rates or real estate

### What should NOT be tagged as ‘Business and Finance’?

- Discussion of buying and selling individual pieces of real estate
- Discussion of individual mortgages or loans (interest rates)
- Organized crime or iIllegal capital enterprises
- Single mention of any of the subcategories: E.g., “Whitney Herd Person y is working at a startup and her day was full of meetings …”

### CORRECT EXAMPLES

"A startup announced a major Series I funding round this quarter, with plans to expand its infrastructure into Southeast Asian markets and pursue a potential IPO by 2026." **LLM 1**

“A company’s revenue growth strategy and expansion into subscription services.” **LLM 2**

"A technology company announced a definitive agreement to acquire a logistics startup to optimize its supply chain and scale its medium-sized business software utilities." **LLM 3**

“A company’s Q4 earnings increased 14% due to growth in a new division.” **LLM 4**

“The startup raised Series B funding and expanded margins.” **LLM 5**

## Careers

|Careers|
|---|
|Apprenticeships|
|Career Advice|
|Career Planning|
|Job Search|
|Job Fairs|
|Resume Writing and Advice|
|Remote Working|
|Vocational Training|
 
### What should be tagged as ‘Careers’?

- Descriptions of any of the listed categories
- Descriptions about finding a job, career trajectory or growth, navigating promotions, etc.
- Job postings or posts from companies,  or potential employers or summaries or reviews thereof
- An employer can also be an educational entity or other governmental agencies run entities,such as  like a a High School, a College or post office etc.
- Professional biographies, either resumes either (resumes or narratives)
- DEI&B discussions in the workplace and how it affects the individual
- Discussions about wWork/life balance as it affects individuals, not the company or workforce as a whole

### What should NOT be tagged as ‘Careers’?

- Mentions of a job title or job posting without going into further detail.

### CORRECT EXAMPLES

"Transitioning from nursing to UX design may seem like a leap, but healthcare professionals bring strong user empathy. Here's a 12-month roadmap including bootcamps, portfolio building, and networking strategies." **LLM 1**

“How to transition from marketing coordinator to product manager.” **LLM 2**

"Navigating a mid-career transition requires a carefully tailored resume; our guide covers how to ask for promotions, transition to remote working, or find vocational training." **LLM 3**

“To transition into UX design, build a portfolio and learn a new prototyping tool.” **LLM 4**

“The post explains how to prepare for a promotion and rewrite your resume.” **LLM 5**


## Crime

|Crime|
|---|
|Crimes Against the Person|
|Crimes Against Property|
|Economic & Financial Crimes|
|Cybercrime|
|Organized & Transnational Crime|
|Statutory Crimes & Public Order Offences|
 
### What should be tagged as ‘Crime’?

- Descriptions of an illegal crime committed against humans and/or property, including:
    - Theft
    - Domestic Violence
    - Arson/Destruction of Property
    - Vandalism
    - Murders or killing in an illegal context
- Aftermath of illegal acts, e.g., the trial of a murderer, the residual effects of the murder on the family of the victim.
- Discussion or description of a criminal trial, including indictment; the accused person does not need to be convicted yet.
- Protest, demonstration or riot that results in destruction of property or injuries to participants or non-participants, regardless of the purpose of the demonstration or who is committing the violence, i.e., the participants, law enforcement, counter-protesters.

### What should NOT be tagged as ‘Crime’?

- An action that incurred a civil lawsuit is not illegal; the act must be against some criminal code.
- Descriptions of actions that are illegal in some contexts but not the context they are presented in, e.g., Roman gladiators killing each other in arena is not a crime

### CORRECT EXAMPLES

"Three suspects were arrested Tuesday in connection with a series of armed robberies targeting convenience stores in the city, with prosecutors announcing charges of aggravated robbery and illegal firearms possession." **LLM 1**

“Details of the burglary case, including arrest, charges, and court proceedings.” **LLM 2**

"The trial of the accused suspect began yesterday morning with the formal reading of the grand jury indictment for arson and aggravated destruction of property." **LLM 3**

“The suspect was charged with arson after burning the warehouse.” **LLM 4**

“Police say the suspect was charged with arson after the fire.” **LLM 5**

## Disasters 

|Disasters|
|---|
|Geographic & Tectonic (Earth)|
|Meteorological & Atmospheric (Weather)|
|Fire|
|Hydrological (water)|
|Environmental & Biological (ecosystems & life)|
 
### What should be tagged as ‘Disasters'?

- Texts on content that focuses on property destruction, evacuation or refugee status because of a disaster or its aftermath
- General negative impacts of the disaster e.g., the impact of a disaster on a city’s power grid
- Deaths and/or human health concerns caused by disasters
- Warnings for upcoming disasters or educational and scientific descriptions of how natural disasters occur
- Human-made disasters such as car accidents, plane crashes, large structure fires, explosions

### What should NOT be tagged as ‘Disasters’?

- Single or passing mentions of a disaster without going into detail of the disaster itself or its impacts

### List of Natural Disasters:

- Avalanche, Coastal Flooding, Cold Wave, Drought, Earthquake, Hail, Heat Wave, Hurricane, Ice Storm, Landslide, Lightning, Riverine Flooding, Strong Wind, Tornado, Tsunami, Volcanic Activity, Wildfire, Winter Weather, Famine/blight/crop failure

### List of Human-Made Disasters

- Car accidents, plane crashes, large structure fires, explosions
 
### CORRECT EXAMPLES

"A major hurricane made landfall on the coast as a Category 4 storm, triggering mandatory evacuations for 500,000 residents and knocking out power to nearly 1.2 million homes across the Gulf Coast." **LLM 1**

“Hurricane damage along the coast: evacuation efforts and infrastructure impact.” **LLM 2**

"Emergency management teams issued urgent evacuation warnings for coastal residents as the Category 4 hurricane approaches, threatening catastrophic riverine flooding." **LLM 3**

“The hurricane destroyed 2,000 homes and caused mass evacuations.” **LLM 4**

“The storm caused evacuations and widespread flooding.” **LLM 5**

## Education

|Education|
|---|
|Adult Education|
|College Education|
|College Planning|
|Postgraduate Education|
|Professional School|
|Undergraduate Education|
|Early Childhood Education|
|Educational Assessment|
|Standardized Testing|
|Homeschooling|
|Homework and Study|
|Language Learning|
|Online Education|
|Primary Education|
|Private School|
|Secondary Education|
|Special Education|

### What should be tagged as ‘Education’?

- Descriptions or texts that cover the listed categories
    - As long as the described education program should result in a formal documentation or proof of completion, such as a (e.g.  diploma, certificates, licenses or, or degrees)
    - This does include learning a new language (irrespective of a diploma or certificate), including
    - This includes resources for e.g. language grammar, conjugation tables, etc.
- Includes dictionary or thesaurus pages, descriptions, and definitions.
- Texts that are course material, such as rubrics or syllabi, as long as it is clear that the program is for a formal education
- Pages like RateMyProfessor and similar texts, since those are part of education assessment

### What should NOT be tagged as ‘Education’?

- Passing or single mentions of students, teachers, student athletes, school administrators or other people commonly associated with schooling without a focus on their role in Education
- Trivia or other content intended to convey facts without a focus on pedagogy or Education itself
- Educational programs that do not result in any certificate for future career building or advancement, e.g., online tutorials, or are just for fans, if they do not mention the education in more detail

### CORRECT EXAMPLES

"A university’s open course site has launched a new undergraduate syllabus for an introductory artificial intelligence course, including weekly rubrics, problem sets, and a final project requirement leading to a verified certificate.”" **LLM 1**

“A guide to applying for MBA programs, including entrance exam requirements.” **LLM 2**

"The university undergraduate syllabus details the complete grading rubrics, exam schedules, and required textbooks needed to earn your formal certificate of completion." **LLM 3**

“The nursing program requires 60 credits and clinical rotations.” **LLM 4**

“The syllabus outlines grading, assignments, and course outcomes.” **LLM 5**

## Entertainment

|Entertainment|
|---|
|Movies|
|Music|
|Television|
|Podcasts|
|Radio|
 
### What should be tagged as ‘Entertainment’?

- Any discussion or description of a piece of media, including movies, music, podcasts, or television
- A piece of media that is self-referential or covers one of the specified categories, e.g., a movie about movies such as “Once Upon a Time in Hollywood”
- Note: each of the specified categories is complex enough to have its own section in these guidelines. Refer to the relevant section for each.

### What should NOT be tagged as ‘Entertainment’?

- Discussion or description of media that does not fall in the specified categories, i.e., books or video games

### CORRECT EXAMPLES

"Last night’s major music awards opened with a medley tribute to a legendary producer, followed by a musician’s historic win for Album of the Year." **LLM 1**

“A documentary about how Hollywood movies are made.” **LLM 2**

"The director’s self-referential film serves as a nostalgic, stylized love letter to the golden era of American television and cinema." **LLM 3**

“The film explores Hollywood’s golden age through satire.” **LLM 4**

“The essay reviews a film and its cinematography.” **LLM 5**

## Events

|Events|
|---|
|Award Shows|
|Business Expos & Conferences|
|Consumer Shows & Conferences|
|Fan Conventions|
|Festivals|
  
### What should be tagged as ‘Events’?

- A description OR background of any example of one of the 3 subcategories
    - The show/conference/expo/convention should be the main focus of the text or described in detail
- The following specific conventions or conferences are included:
    - Online and offline business conventions 	
    - Internal lLeadership conferences of businesses, militaries or religious organizations

### What should NOT be tagged as ‘Events’?

- Single mentions of any of the subcategories
     - E.g., “After visiting the MTV Movie Awards, Leonardo DiCaprio was seen driving home in his Tesla with a young woman in the passenger seat. “

### CORRECT EXAMPLES

"A large festival drew over 300,000 attendees, featuring keynotes from industry executives alongside film premieres and 2,000 musical acts across 100 venues." **LLM 1**

“What to expect at a consumer event, including keynote speakers and product launches.” **LLM 2**

"The annual consumer electronics expo will kick off next Tuesday, featuring corporate keynote speeches, product design panels, and international business conventions." **LLM 3**

“The trade show showcased over 1,000 new consumer tech products.” **LLM 4**

“The conference agenda and speaker lineup are described in detail.” **LLM 5**

## Family and Relationships

|Family and Relationships|
|---|
|Bereavement|
|Dating|
|Divorce|
|Eldercare|
|Marriage and Civil Unions|
|Parenting|
|Adoption and Fostering|
|Daycare and Preschool|
|Internet Safety|
|Parenting Babies and Toddlers|
|Parenting Children Aged 4-11|
|Parenting Teens|
|Special Needs Kids|
|Single Life|

### What should be tagged as ‘Family and Relationship’?

- Descriptions or texts that go into detail on any of the categories listed
- Discussion on any topic, if it is also laid out how this particular subject affects personal relationships with their family or parenting
    - E.g., Discussions or descriptions on LGBTQ+ and the effect of the person's identity on their family relationships, parenting, etc.

### What should NOT be tagged as ‘Family and Relationship’?

- Just the mention of someone being a parent,  without providing details on their parenting skills, thoughts etc.
    - (e.g. E.g., “MaryamABC is a parent of 2. They are She is getting a makeover and making a career change.”)
- Just the mention of having a family, being with family etc.
- A single or passing mention of some relationship, e.g., brother, wife, aunt, child, without the text going into detail of that relationship.

### CORRECT EXAMPLES

"After my divorce, co-parenting a 7-year-old was harder than I expected. Here's how my ex and I established communication boundaries that actually put our daughter's school schedule first." **LLM 1**

“How to help teenagers build healthy screen-time habits without constant conflict.” **LLM 2**

"This article explores the nuanced journey of adopting and fostering special needs children, outlining how parenting dynamic shifts affect a couple's marriage." **LLM 3**

“As a single parent, balancing work and raising teens is challenging.” **LLM 4**

“The piece discusses parenting a child with special needs.” **LLM 5**

## Fine Art

|Fine Art|
|---|
|Costume|
|Dance|
|Design|
|Digital Arts|
|Fine Art Photography|
|Modern Art|
|Opera|
|Theater|
 
### What should be tagged as ‘Fine Art’?

- Texts that discuss arts that are created by a professional artist, or someone that gets paid to create the art or intends to sell it. It does not have to be their main income.
    - E.g., art displayed input up in an exhibition or museum, jewelry making and design
    - E.g. jewelry making & design
- Texts that cover the life and work of a professional artist, or someone who gets paid to create art, or intends to sell it.
- Descriptions of formal college level art classes, such as university-level, basically art classes or education
- Any art program that prepares someone to become a professional artist
- Discussions of classical movies, classical music, if in context of music or movies being an art.
- Galleries & Art Shows of any professional level

### What should NOT be tagged as ‘Fine Art’?

- Local or community Non-college art workshops or classes
- Non-college Art Classes (at high schools or extracurricular)
- Art Youth programs

### CORRECT EXAMPLES

"A sculptor opens her first solo retrospective at a leading museum, featuring large-scale bronze works exploring Black feminine identity.” **LLM 1**

“A retrospective on a painter’s cubism period and its influence on modern art.” **LLM 2**

"The local university is offering a formal, college-level modern art course focusing on professional digital arts, design methodologies, and museum exhibition curating." **LLM 3**

“The exhibit features modernist sculptures by professional artists.” **LLM 4**

“The exhibit profiles a professional painter and her museum show.” **LLM 5**

## Food & Drink

|Food & Drink|
|---|
|Alcoholic Beverages|
|Barbecues and Grilling|
|Cooking|
|Desserts and Baking|
|Dining Out|
|Food Allergies|
|Food Movements|
|Healthy Cooking and Eating|
|Non-Alcoholic Beverages|
|Vegan Diets|
|Vegetarian Diets|
|World Cuisines|
 
### What should be tagged as ‘Food & Drink’?

- Recipes of any of the listed categories
    - this includes vegan and vegetarian diets
- Discussion or mentions of any recipe or dish
- In order for a text to count as world cuisine, the region/country of origin should be mentioned explicitly.

### What should NOT be tagged as ‘Food & Drink’?

- Single or passing mention of some kind of food or drink without going into detail of the listed categories

### CORRECT EXAMPLES

"This classic Neapolitan ragù from the Campania region simmers for six hours with plum tomatoes, pork ribs, and a soffritto of celery, carrot, and onion — the fat from the meat slowly enriching the sauce." **LLM 1**

“How to make authentic Neapolitan pizza at home.” **LLM 2**

"This authentic Mexican world cuisine recipe guides you through traditional baking techniques to create the perfect vegan-friendly tres leches dessert." **LLM 3**

“This Thai curry uses lemongrass and galangal for aroma.” **LLM 4**

“This recipe explains how to make Thai curry.” **LLM 5**
 
## Genres 

|Genres|
|---|
|Nature|
|Action/Adventure|
|Animation & Anime|
|Biographies|
|Comedy|
|Documentary|
|Drama|
|Factual|
|Family/Children|
|Fantasy|
|History|
|Holiday|
|Horror|
|Lifestyle|
|Music Video|
|Musicals|
|Mystery|
|Reality TV|
|Romance|
|Science Fiction|
|Soap Opera|
|Special Interest (Indie/Art House)|
|Talk Show|
|True Crime|
|Western|
|Young Adult|
|Sports Radio|
|Talk Radio|
|Public Radio|
|Gameshows|
 
### What should be tagged as ‘Genres’?

- Content or text that describes, discusses, reviews or showcases creative works that fall into one of the specified genres
- Content designed to allow the reader to discover or categorize content based on established narrative, stylistic or genre conventions, including: 
    - definitions or a genre
    - lists or examples of top entries for a genre
    - how to distinguish one genre from another
    - history of a genre
- Satirical works that clearly comment on one genre or another, e.g., “The Producers” is a commentary on Musicals

### CORRECT EXAMPLES

"Afrofuturism as a genre blends African cultural traditions with science fiction themes to imagine futures centered on Black identity." **LLM 1**

“What defines film noir and how it differs from neo-noir.” **LLM 2**

"Understanding the precise history of the Science Fiction genre requires analyzing how its narrative and stylistic conventions differ fundamentally from pure Fantasy." **LLM 3**

“Film noir is defined by chiaroscuro lighting and morally ambiguous heroes.” **LLM 4**

“The article explains how to distinguish horror from thriller.” **LLM 5**

## Healthy Living

|Healthy Living|
|---|
|Children's Health|
|Fitness and Exercise|
|Participant Sports|
|Running and Jogging|
|Men's Health|
|Nutrition|
|Senior Health|
|Weight Loss|
|Wellness|
|Alternative Medicine|
|Herbs and Supplements|
|Holistic Health|
|Physical Therapy|
|Smoking Cessation|
|Women's Health|

### What should be tagged as ‘Healthy Living’?

- Discussions on any of the listed categories in more detail
- This includes suggestions on how much water to drink, carbohydrates, fat, proteins to eat in order to stay healthy
- The category ‘Alternative Medicine’ does covers all kinds of alternative medicine ‘facts’, regardless of whether there has been empirical evidence of the treatment actually working, we **do not** determine if a treatment is actually working, or if the given information is false or fake.

### What should NOT be tagged as ‘Healthy Living’?

- Single mentions of any of the topics
- Simple mention of a health/fitness professional without going into any details of healthy living

### CORRECT EXAMPLES

"Incorporating 30 minutes of Zone 2 cardio three times a week can significantly improve mitochondrial efficiency, lower resting heart rate, and support long-term metabolic health without overtraining." **LLM 1**

“Daily habits to improve mental wellness and reduce stress.” **LLM 2**

"To optimize physical therapy outcomes, our wellness guide outlines the ideal ratio of proteins, fats, and carbohydrates your body needs during daily exercise." **LLM 3**

“Adults should drink 2–3 liters of water daily for hydration.” **LLM 4**

“The guide explains how protein intake affects fitness goals.” **LLM 5**

## Hobbies & Interests

|Hobbies & Interests|
|---|
|Antiquing and Antiques|
|Arts and Crafts|
|Beadwork|
|Candle and Soap Making|
|Drawing and Sketching|
|Jewelry Making|
|Needlework|
|Painting|
|Photography|
|Scrapbooking|
|Woodworking|
|Beekeeping|
|Birdwatching|
|Cigars|
|Collecting|
|Comic Books|
|Stamps and Coins|
|Content Production|
|Audio Production|
|Freelance Writing|
|Screenwriting|
|Video Production|
|Games and Puzzles|
|Board Games and Puzzles|
|Card Games|
|Roleplaying Games|
|Genealogy and Ancestry|
|Magic and Illusion|
|Model Toys|
|Musical Instruments|
|Paranormal Phenomena|
|Radio Control|
|Sci-fi and Fantasy|
|Workshops and Classes|

### What should be tagged as ‘Hobbies & Interests’?

- Detailed descriptions that match any of the listed categories, including DIY content or tutorials, in the context of an individual’s hobbies or interests
- Note: many Hobbies and Interests will frequently coincide with other IAB categories, e.g., Jewelry Making and Style, Fashion and Beauty.
- Puzzles and games need to be physical rather than video games (e.g., board games, magazines)
- For Photography: The text must go into detail on cameras or photography methodology
- Only include DIY projects if they match any of the listed categories

### What should NOT be tagged as ‘Hobbies & Interests’?

- Single or passing mention of a listed category without delving into the topic as a hobby any of the categories or aspects of them
- Discussion of the resulting product of a listed hobby without discussion of the hobby itself, e.g., content about honey without discussing beekeeping as well
- For Photography, single mentions of taking pictures without going into detail of the camera itself or photography as an activity
    - E.g. single mentions of taking pictures or photography

### CORRECT EXAMPLES

"Getting started in amateur radio astronomy requires only a used telescope (8-inch aperture is ideal for beginners), a red flashlight, and Stellarium software to track celestial objects." **LLM 1**

“A beginner’s guide to woodworking tools and techniques.” **LLM 2**

"This comprehensive DIY woodworking tutorial provides a step-by-step layout for crafting your own physical board game table using basic studio tools." **LLM 3**

“To start beekeeping, you need a hive box and smoker.” **LLM 4**

“The tutorial walks through watercolor techniques and brush selection.” **LLM 5**

## Holidays

|Holidays|
|---|
|National & Civic Holidays|

### What should be tagged as ‘Holidays’?

- Description of legally recognized holidays or holidays which are celebrated by a notable percentage of the population across the world
    - The frequency of those holidays should be less than 2 times per year
    - This includes commercialized holidays such as Valentine’s day, Mother’s day, Halloween etc.
    - This includes major religious holidays like Easter, Diwali
    - This includes major holidays for countries other than the US or Europe, such as Diwali or the Lunar New Year
- Text should contain information about the Holiday itself, or its background, or how it is celebrated, or any preparations, (e.g., Christmas decor, Halloween costume crafting etc.)

### What should NOT be tagged as ‘Holidays’?

- Descriptions of sales around a holiday.
- Using a holiday to specify a particular calendar date
    - E.g., “the weather in Arizona is nice between Halloween and Easter.”
- Single mentions of any of the holiday
    - E.g., “I went home for Easter celebrations and met up with a bunch of high school friends while I was there.”
- Note: the category Holidays refers to the actual day of celebration/recognition, i.e., not a trip or vacations might be expected from the use of the word in Commonwealth English

### EXAMPLES

"Diwali, the Hindu festival of lights, typically falls in October or November and is celebrated over five days with the lighting of oil lamps, fireworks, exchange of sweets, and the worship of Lakshmi, goddess of prosperity." **LLM 1**

“Christmas traditions around the world.” **LLM 2**

"As families across the country begin crafting elaborate Halloween costumes, we take a look back at the unique historical background of this globally celebrated day." **LLM 3**

“Diwali celebrates the triumph of light over darkness.” **LLM 4**

“The article explains how Diwali is celebrated and prepared for.” **LLM 5**

## Home & Garden

|Home & Garden|
|---|
|Gardening|
|Home Appliances|
|Home Entertaining|
|Home Improvement|
|Home Security|
|Indoor Environmental Quality|
|Interior Decorating|
|Landscaping|
|Outdoor Decorating|
|Remodeling & Construction|
|Smart Home|

### What should be tagged as ‘Home & Garden’?

- Descriptions of real homes, (i.e. not virtual or fictional), where people live (e.g. **NOT** haunted houses)
- Content regarding Text about house work, like laundry, ironing, cleaning, decluttering, home organization, etc.
- For clarification:
    - ‘Home appliances’ are electric household equipment, used for cooking, cleaning or food preparation or storage, maintaining clothes
        - This includes wWine fridges, kegerators, sewing machines or other “luxury” appliances
        - This excludes humidors or other appliances that are not intended for food or clothing, cigars aren’t food nor clothes
    - The category ‘Indoor environments’ refers to devices meant to control the temperature and air within a home cleaning articles/how-tos/recommendations
        - This includes cleaning articles/how-tos/recommendations. The recommended subcategory is “Indoor Environment Quality”
    - The category ‘Smart Home’ refers to internet-connected pieces of technology, which are connected with a household appliance or indoor environment device
    - ‘Home Entertaining’ should only refer to texts about actual objects that are used while entertaining guests.
    - ‘Home Improvement’ includes maintenance of shared living spaces, such as fixing apartment elevators, as well as maintenance for single family homes, apartments or condos
        - This includes simple maintenance like fixing light bulbs
- Content regarding Text about house work, like laundry, ironing, cleaning, decluttering, home organization, etc.
- The category ‘Home Entertaining’ should only refer to texts about actual objects that are used while entertaining guests.
- The category ‘Home Improvement’ should be thought of as ‘Home Improvement and Maintenance’,
    - This includes shared living spaces, like elevators etc. not just a single family home, or the inside of an apartment or condo
    - This includes maintenance like fixing light bulbs
- Real Estate Listings for houses/condos.

### What should NOT be tagged as ‘Home & Garden’?

- Single mentions of any of the categories or a person’s housing status without further discussion of any of the above categories. It should go into greater detail
- Attractions or historic sites whose current focus is not as a dwelling, such as historic houses, haunted houses, the White House or Buckingham Palace

### EXAMPLES

"Replacing your single-pane windows with double-glazed units can reduce heat loss by up to 40%. Here's how to measure, order, and install them in a weekend without hiring a contractor." **LLM 1**

“How to install smart lighting in your home.” **LLM 2**

"Upgrading your smart home infrastructure with an internet-connected thermostat is a great way to improve your indoor environmental quality and reduce home utility costs." **LLM 3**

“To improve indoor air quality, use HEPA filters and dehumidifiers.” **LLM 4**

“The post explains how to fix a leaking faucet and organize a pantry.” **LLM 5**

## Law 

|Law|
|---|
|Civil Law|
|Family Law|
|Litigation|
|Class Action Suits|
|Immigration Law|
|Criminal Law|
|Public Law|
|Business and Corporate Law|
|International Law|
|Professional and Academic Legal Forums|
 
### What should be tagged as ’Law and Legal Discussions’?

- Content discussing Texts about bills, contracts, legal documents, policies (either state, or national or international), including immigration processes
- Content related to law making,  (legislation) or legal adjudication
- Courtroom or lawsuit transcripts or summaries
- Court rooms and cases and lawsuits which go into detail of the law to be tried
- Events in court rooms that are directly related to the case or final decision, civil or criminal
    - E.g., “‘Summary of the first trial in the case of Amber Heard vs. Johnny Depp. Depp was asked to give his statement with respect to x….”’ → ‘**Law and Legal Discussions**’.
    - Legal proceedings of a filed court case
    - Real court case OR real details of real Law
- Traffic violations that also mention a trial for the violation or the specifics of the law that was broken
- Descriptions or texts about Immigration processes
- Texts that explain or detail the work of professionals in the legal industry, e.g. lawyers, judges etc.

### What should NOT be tagged as  ’Law and Legal Discussions’?

- Single mentions of a law or court case without further discussion
- Legal disclosures at the end of webpages/articles/promotions, i.e., boiler plate text or Terms of Service
- Terms of Service etc.
- Discussion of lLaw eEnforcement or police action **without any explicit discussion/summary of the exact law broken or charge**
- Any description of a crime and summary of what the accused was charged with. → ‘**Law and Legal Discussions**’
- Any description  of law enforcement is NOT ‘Law and Legal Discussions’, unless it goes into detail about the law being enforced → police action by itself is not Law.
    - I.e. If the text explains how the law is broken then it is a part of Law
    - → **IF** the article only talks about crime/law enforcement etc. it **should NOT** have any IAB category.
- Mentions of a potential court case that does not go into the details or specifics of the laws to be tried
    - E.g., “‘After the first trial in the case of Amber Heard vs. Johnny Depp we saw Johnny Depp driving away in his brand new BMW”’ → **NOT ‘Law and Legal Discussions’**

### EXAMPLES

"In her ruling, the judge found that the regulator had failed to prove that a digital token constituted a security under the applicable legal test, a decision that could reshape how the agency classifies digital assets going forward." **LLM 1**

“Understanding the legal implications of non-compete agreements.” **LLM 2**

"A detailed legal summary of the high-profile civil lawsuit courtroom transcripts reveals exactly how the binding terms of the corporate contract were broken." **LLM 3**

“The lawsuit alleges breach of contract under Section 4B.” **LLM 4**

“The article explains the contract dispute and the claims in court.” **LLM 5**

## Medical Health

|Medical Health|
|---|
|Cosmetic Medical Services|
|Diseases and Conditions|
|Allergies|
|Blood Disorders|
|Bone and Joint Conditions|
|Brain and Nervous System Disorders|
|Cancer|
|Cold and Flu|
|Dental Health|
|Diabetes|
|Digestive Disorders|
|Ear, Nose and Throat Conditions|
|Endocrine and Metabolic Diseases|
|Hormonal Disorders|
|Menopause|
|Thyroid Disorders|
|Eye and Vision Conditions|
|Foot Health|
|Heart and Cardiovascular Diseases|
|Infectious Diseases|
|Injuries|
|First Aid|
|Lung and Respiratory Health|
|Mental Health|
|Reproductive Health|
|Birth Control|
|Infertility|
|Pregnancy|
|Sexual Health|
|Sexual Conditions|
|Skin and Dermatology|
|Sleep Disorders|
|Substance Abuse|
|Pharmaceutical Drugs|
|Medical Tests|
|Surgery|
|Vaccines|

### What should be tagged as ‘Medical Health’?

- Any text that discusses a specific disease in greater depth, including:
    - Disease symptoms
    - Causes of a disease & underlying biological processes
    - Disease preventions
- Descriptions of clinical trials as it relates to one of the listed categories of medical health
- Note: tThe category ‘Skin and Dermatology’ only applies if the text covers some skin diseases or injuries in more detail
- Any referenced or interviewed medical professional have to be licensed

### What should NOT be tagged as ‘Medical Health’?

- Single mentions of a disease or other categories of ‘Medical Health’
- Discussion of alternative medicine or other non-evidence-based care practices.
    - These should be labeled with Alternative Medicine under Health Living
- References or interviews of non-licensed medical professionals, this includes chiropractitioners, physical therapists, massage therapists, and other alternative medicine practitioners.

### EXAMPLES

"Celiac disease triggers an autoimmune response when gluten is ingested, causing the immune system to attack the villi lining the small intestine, impairing nutrient absorption and leading to symptoms including chronic fatigue, bloating, and anemia." **LLM 1**

“Symptoms, causes, and treatment options for Type 2 diabetes.” **LLM 2**

"A licensed oncologist published a breakthrough clinical trial studying the underlying biological causes and early symptoms of lung and respiratory system cancers." **LLM 3**

“Type 2 diabetes occurs when cells become insulin‑resistant.” **LLM 4**

“The article describes symptoms, causes, and treatment of diabetes.” **LLM 5**

## Music Sub-Category under Enterainment

|Music|
|---|
|Adult Album Alternative|
|Adult Contemporary Music|
|Alternative Music|
|Blues|
|Children's Music|
|Classic Hits|
|Classical Music|
|College Radio|
|Comedy (Music and Audio)|
|Contemporary Hits/Pop/Top 40|
|Country Music|
|Dance and Electronic Music|
|Gospel Music|
|Hip Hop Music|
|Inspirational/New Age Music|
|Jazz|
|Oldies/Adult Standards|
|R&B/Soul/Funk|
|Reggae|
|Religious (Music and Audio)|
|Rock Music|
|Songwriters/Folk|
|Soundtracks, TV and Showtunes|
|World/International Music|
|Urban Contemporary Music|
|Variety (Music and Audio)|

### What should be tagged as ‘Music’?

- Discussions, summaries, reviews of audiobooks or podcasts
- Excerpts or full lyrics of a song
- Discussion of the lyrics of a song
- Pages of song lyrics
- Review of an album release
- Discussion of production or behind the scenes of a song
- Discussions about Music Videos and behind the scenes of this video
- Discussion of a musicians or bands career
- Texts also covering the music studio, only if it focuses on the movies this studio has produced or is currently producing
- Discussions or Descriptions of the music of a video game, movie or TV show.
- Texts talking about how listening to music is their hobby, expressing excitement about a specific song/album or music as a whole, how it impacts their life etc.
- Discussion of a particular music style or work of a musician or studio

### What should NOT be tagged as ‘Music’?

- Single mentions of a music studio name
- Texts covering the business aspects and finances of Studios, without mentioning the songs/albums this studio has produced

### EXAMPLES

"The rapper’s new album opens with a West Coast funk groove before pivoting to introspective verses about legacy and competition — a structural choice that mirrors the album's central tension between confidence and vulnerability." **LLM 1**

“A review of an artist’s latest album and its lyrical themes.” **LLM 2**

"The veteran rock band's new album release features an incredibly raw behind-the-scenes production style alongside a deep, poetic discussion of their written lyrics. **LLM 3**

“The pop star’s album uses folk instrumentation and narrative lyrics.” **LLM 4**

“The review analyzes song lyrics and the album’s production.” **LLM 5**

## Personal Celebrations & Life Events 

|Personal Celebrations & Life Events|
|---|
|Anniversary|
|Baby Shower|
|Bachelor Party|
|Bachelorette Party|
|Birth|
|Birthday|
|Funeral|
|Graduation|
|Prom|
|Wedding|

### What should be tagged as ‘Personal Celebrations & Life Events’?

- Descriptions of events/celebrations or the planning of an event that matches any of the listed categories in a **person’s life**, including:
    - This includes related events or events that derive from any of the categories, (e.g., gender reveal ceremonies, engagement parties, etc.)
    - This includes both personal accounts of the writer, e.g., “at my wedding….”, and those written about the events of someone else, e.g., “Rihanna gave birth….”events of the writer of the page (e.g. my wedding), as well as events of someone else (e.g. Rihanna gave birth)
    - Personally created webpages for a person’s graduation or couple’s wedding, etc.
    - Content that lists out event details, such as when and where it will take place
    - Note that the size of the event does not matter, (e.g.  i.e., number of attendees)
    - This includes text that list out event details, like when and where
- Obituaries should include details about the funeral or other events surrounding the funeral (like wake, burial, gathering afterwards)
- Important  life milestones or celebrations outside of the listed categories are included as long as they are culturally recognized celebrations or milestones, (e.g., Bar Mitzvahs, Baptisms)
- Graduation includes formal higher level graduation (high school, college etc.) as well as graduation from entities that allow you to pursue a specific career, e.g., Military Boot Camp, etc.

### What should NOT be tagged as ‘Personal Celebrations & Life Events’?

- Passing or single mentions of any of the listed life events that do not go into detail of the event itself, Higher level discussions or single mentions on any of the listed categories, e.g., “We got married in the month of June and have been married for 5 years”
- Obituaries without any greater details on the events
- Celebrations of a company's, brand’s, movie’s or any other non-personal movies’ milestones do not count, e.g., anniversary of a movie, 1 millionth iPhone sold

### EXAMPLES

"We're hosting Sarah's Bat Mitzvah on June 14th at Temple Beth Shalom, followed by a reception at the Marriott downtown. Formal attire requested; RSVP by May 30th." **LLM 1**

“How to plan a wedding on a budget.” **LLM 2**

"The family published a beautifully written obituary detailing the upcoming funeral service, wake, and burial gatherings planned for their beloved grandfather." **LLM 3**

“The wedding ceremony took place at sunset with 200 guests.” **LLM 4**

“The page shares wedding details, venue, and guest plans.” **LLM 5**

## Personal Finance

|Personal Finance|
|---|
|Consumer Banking|
|Financial Assistance|
|Government Support and Welfare|
|Student Financial Aid|
|Financial Planning|
|Frugal Living|
|Home Utilities|
|Gas and Electric|
|Internet Service Providers|
|Phone Services|
|Water Services|
|Insurance|
|Health Insurance|
|Home Insurance|
|Life Insurance|
|Motor Insurance|
|Pet Insurance|
|Travel Insurance|
|Personal Debt|
|Credit Cards|
|Home Financing|
|Personal Loans|
|Student Loans|
|Personal Investing|
|Hedge Funds|
|Mutual Funds|
|Options|
|Stocks and Bonds|
|Personal Taxes|
|Retirement Planning|
|Home Purchase|
|Home Refinancing|

### What should be tagged as ‘Personal Finance’?

- Discussions or texts on any of the listed categories as they relate to a person’s own finances, i.e., not a business or corporate entity, personal life in more detail
    - This includes collectibles as investments, such as (NFTs, crypto currency and gold), if the intent is to sell them at a higher price later on
- Note: This includes food stamps and other government assistance

### What should NOT be tagged as ‘Personal Finance’?

- Content surrounding gambling and lottery

### EXAMPLES

"If you're 35 with $80,000 in a 401(k) and a $15,000 student loan at 5.8% interest, most financial planners recommend prioritizing the loan payoff before increasing retirement contributions above your employer match." **LLM 1**

“How to pay off credit card debt faster.”  **LLM 2**

"Retirement planning requires smart personal investing, such as diversifying your long-term portfolio across low-cost mutual funds, stocks, and bonds." **LLM 3**

“A Roth IRA grows tax‑free and allows penalty‑free withdrawals after age 59½.” **LLM 4**

“The article explains credit card debt payoff strategies.” **LLM 5**

## Pets

|Pets|
|---|
|Birds|
|Cats|
|Dogs|
|Fish and Aquariums|
|Large Animals|
|Pet Adoptions|
|Pet Supplies|
|Reptiles|
|Veterinary Medicine|

### What should be tagged as ‘Pets’?

- Content or discussions that goes into detail regarding care or ownership for any of the listed categories of animals above or related issues **except** if they are listed in ‘What should NOT be tagged as ‘Pets, pet care and animals’
- Any discussions of any listed animal category must be clear that the animal is a domesticated pet and held by humans at home, a stable or for work, i.e., not a wild or feral example of the animal
- Discussions, that explicitly mention that the pet is held by humans at home, at a stable, for work, as long as it is not excluded below
    - Dogs, birds, horses etc.
- Note that Veterinary Medicine only covers professional caring for animals by licensed veterinarians.

### What should NOT be tagged as ‘Pets’?

- Any wildlife and animals in the wild or zoos
- Domesticated animals, that are held for food production, (e.g. meat cow, dairy cow)
- Animals held in zoos
- Descriptions of toys that look like animals, e.g., teddy bears, teddies

### EXAMPLES

"Bernese Mountain Dogs are prone to hip dysplasia, so owners should schedule annual orthopedic screenings starting at age two. Low-impact exercise like swimming is preferable to running on hard surfaces." **LLM 1**

“How to train a puppy using positive reinforcement.” **LLM 2**

"Providing proper care for domesticated dogs requires routine veterinary medicine checkups, high-quality pet supplies, and consistent behavioral training at home." **LLM 3**

“To train a dog, use positive reinforcement and consistent cues.” **LLM 4**

“The article explains how to care for an indoor cat.” **LLM 5**

## Politics

|Politics|
|---|
|Civic affairs|
|Elections|
|Political Issues & policy|

### What should be tagged as ’Politics’?

- Political ideologies, science or comparison of political views, including definitions of socio-economic systems, histories of various political movements or politicians, etc.
    - This includes definitions of capitalism, socialism etc.
- International relations or diplomacy
- Campaigning & Elections, including fundraising for or donations to political parties/candidates
- This includes fundraising for or donations to political parties/candidates
- Actions taken by politicians, appointed or non-elected government officials (including monarchs) or political party in the scope of enforcing or modifying government policy
    - **This excludes** voters, or citizens or celebrities who aren’t officials but members of a political party, e.g., Kid Rock releasing a song that criticizes Joe Biden
- Controversial issues or scandals involving a political figure which has clear political ramifications or effects or more general issues that are debated politically, e.g., abortion rights, gay marriage, climate change
- or scandals involving a political figure which has clear political ramifications or effects
    - that are debated politically, e.g. abortion rights, gay marriage, climate change
- Activist groups with political leanings or politically-oriented community groups, including school clubs or student organizations whose actions are directly related to politics, e.g., Turning Point USA
- This includes school clubs as long as their actions are directly related to politics
- Conventions, rallies or large gatherings to support a candidate or decide the future of a political party or group
- Personal matters of politicians that have ramifications on the political landscape itself, e.g., Donald Trump’s tax returns, Hunter Biden’s laptop, etc.
- Note: the above criteria apply to content regarding both current and historic events, e.g., the 1920 and the 2020 US elections

### What should NOT be tagged as ’Politics’?

- Single mentions of politicians or political debates or events
- Private or personal matters of politicians or elected officials that do not have any ramifications or impact on politics.
    - E.g. “Who is AOC’s partner? What does Obama do on his day off?”
- War descriptions or preparations or summaries of historical wars,  (e.g. the rise of the Imperial Japanese army and the various wars they fought in the 20th century)

### EXAMPLES

"The Senate defense committee voted 18-9 along party lines to advance the revised annual defense spending bill, which includes a $40 billion increase in military spending and new restrictions on military aid to nations with documented human rights violations." **LLM 1**

“Analysis of the 2024 U.S. election results and policy implications.” **LLM 2**

"The prime minister's active diplomatic campaign focused heavily on international relations and modifying macro economic policy to address global climate change." **LLM 3**

“The bill proposes raising the minimum wage to $15.” **LLM 4**

“The article discusses election fundraising and policy positions.” **LLM 5**

## Pop Culture

|Pop Culture|
|---|
|Celebrity relationships|
|Celebrity families|
|Celebrity pregnancy|
|Celebrity homes|
|Celebrity deaths|
|Celebrity scandal|
|Celebrity style|
|Humor and Satire|

### Definition of a Celebrity

- A celebrity is someone who is an easily recognizable figure since the time of motion pictures
    - More detailed: **Celebrity** is a condition of fame and broad public recognition of a person or group as a result of the attention given to them by mass media. An individual may attain celebrity status from having great wealth, their participation in sports or the entertainment industry, their position as a political figure, or even from their connection to another celebrity.
- As a general rule, to be a celebrity, a person must meet the above criteria in the time since the beginning of motion pictures, i.e., roughly the early 1900s.tThis should be time bound since the start of Motion Pictures.
    - William Shakespeare → No
    - Marylin Monroe → Yes

### What should be tagged as ‘Celebrities and Pop Culture’?

- Texts or articles that cover any of the listed categories as they pertain to a celebrity.
    - E.g., “Kim Kardashian bought a new house.”
- Bizarre or scandalous behaviors of celebrities, such as Kanye West’s tweets
- ‘Wacky’ behaviors of celebrities, like Kanye West tweets (it would fall under ‘scandal’)

### What should NOT be tagged as ‘Celebrities and Pop Culture’?

- Fictional celebrities or historical figures
- Single or passing mentions of a celebrity in a text if that text does not go into detail for one of the above listed categories

### EXAMPLES

"Chappell Roan's rise under 12 months has made her the defining celebrity narrative of 2024." **LLM 1**

“Kylie Jenner’s latest business move and its impact on her brand.” **LLM 2**

"Mass media outlets are flooded with celebrity news today following a bizarre, scandalous public Twitter rant from a famous pop icon regarding their family relationship." **LLM 3**

“Kim Kardashian purchased a $70M Malibu home.” **LLM 4**

“The article covers a celebrity breakup and social media reaction.” **LLM 5**

## Real Estate

|Real Estate|
|---|
|Rental property|
|Apartments|
|Developmental Sites|
|Hotel Properties|
|Houses|
|Industrial Property|
|Land and Farms|
|Office Property and Rental|
|Real Estate Buying and Selling|
|Real Estate Renting and Leasing|
|Retail Property|
|Vacation Properties|

### What should be tagged as ‘Real Estate’?

- Pages about renovation, developing, buying, selling and renting property, with a focus on the property itself, including:
    - it should be focused on the property itself.
    - This includes buying or selling Development/Renovations/Buying/Selling a single-family home where the sellers currently live when there is a clear intent to sell or rent the property, where people are living by themselves.
    - Development/Renovations/Buying/Selling of houses, apartments, hotels, vacation properties, farm land, offices, retail or other commercial properties where the current sellers do not live
    - This includes RrReviews of rentals, as long as it refers to the property and NOT the landlord's personality.
    - Development/Renovations/Buying/Selling of apartments, hotels, vacation properties, farm land, offices, retail etc.
    - Note: For houses,: renovations and improvements are only considered ‘Real Estate’, IF it clearly states that those improvements are for the purpose of selling the house, i.e., general home improvements without intent to sell should be labeled as **Home and Garden**
- Text talking about flipping houses or the process thereof
- Listings for properties/houses to sell, sublets or rentals
- Media (i.e. TV shows, podcasts or other media coverage) about buying/selling real estate

### What should NOT be tagged as ‘Real Estate’?

- Description of home improvements (where people live) without any mention of selling or renting the property afterwards. General home improvements without intent to sell should be labeled as **Home and Garden**
- Even if it talks about how the improvement raises the value of the house, if there is no selling or renting intention, it is not ‘Real Estate’

### EXAMPLES

"This 3-bed, 2-bath craftsman bungalow in Pasadena has been freshly staged with new hardwood floors and an updated kitchen — priced at $1.175M to attract buyers before spring inventory peaks." **LLM 1**

“Tips for buying your first investment property.” **LLM 2**

"This active real estate listing features a beautifully renovated single-family home for sale, showcasing detailed property specifications and a prime suburban location." **LLM 3**

“This 3‑bedroom home is listed for $450,000 and includes a renovated kitchen.” **LLM 4**

“The listing discusses the property, price, and rental terms.” **LLM 5**

## Religion & Spirituality

|Religion & Spirituality|
|---|
|Agnosticism|
|Astrology|
|Atheism|
|Buddhism|
|Christianity|
|Hinduism|
|Islam|
|Judaism|
|Sikhism|
|Spirituality|
 
### What should be tagged as ‘Religion & Spirituality’?

- Discussions or texts that cover real-world religions and any of the listed subcategories, including:
    - This also includes a real world religion inside a fictional setting
    - This includes Real-World forgotten or morobund or not widely practiced religions such as European Paganism, Minoan, Zoroastrianism, faith healers, yogis, etc.
    - This includes cults,
    - This includes Faith healers, yogis
    - Cults and disputed religions, such as ScientologyThis includes disputed religions such as Scientology
    - This includes actions taken by members of a religion or liturgical organization
    - This includes articles about atheists
    - This includes excerpts or discussions about holy books
- Biographies or memoirs of religious figures, including quotations
- Excerpts or analyses of religious texts
- Note: content or recipes related to religious dietary restrictions will often coincide with Food and Drink

### What should NOT be tagged as ‘Religion * Spirituality’?

- Fictional religions/gods/supernatural beings that only occur in fiction, e.g., Game of Thrones, (e.g., Game of Thrones)
- Conspiracy Theories
- Ghosts or Exorcisms (This should be → Paranormal Activity under → ‘**Hobbies & Interests**’ only)
- Texts about antisemitism or prejudice against a religion

### EXAMPLES

"Catholisism observes the seven sacraments." **LLM 1**

“How Buddhists practice mindfulness meditation during daily life.” **LLM 2**

"The theological textbook provides an in-depth analysis of ancient Islamic historical texts, alongside detailed philosophical commentaries on various holy books." **LLM 3**

“Buddhism teaches the Four Noble Truths and the Eightfold Path.” **LLM 4**

“The essay discusses the meaning of a holy text and its rituals.” **LLM 5**

## Science 

|Science|
|---|
|Biological Sciences|
|Chemistry|
|Environment|
|Genetics|
|Geography|
|Geology|
|Physics|
|Space and Astronomy|
|Weather|
|Behavioral Sciences|

### What should be tagged as ‘Science’?

- Content that discusses, describes, explains or goes into detail for any of the above categories
- Science pages need to discuss, describe or go into detail of the science behind any of the categories
    - It has to go into detail about how something works scientifically or discuss things in scientific terms.
    - This includes speculative sci-fi science or science in a science fiction context, e.g., description of the engine of a fictional star ship, as long as it is written in a way that makes it read like a science discussion.
    - This includes a scientific discussion of chemical compounds in beauty products or nutritional value of specific food groups, as long as it focuses on the chemistry of the compounds or their interaction with the human body.
    - This includes medical science breakthroughs, as long as it also dives into the science of the breakthrough and not just mentions it
- Scientific articles or popular news sites summaries of scientific articles
- Summary of a scientific experiment, which includes hypothesis, methods and results, either implicitly or explicitly.
- Texts talking about the workings and science of any medical device,  (e.g. heart beat monitor, artificial heart, dialysis device/machine)

### What should NOT be tagged as ‘Science’?

- Articles about alternative medicine and sciences, (e.g. homeopathy, healing crystals)
- Mentions about chemical compounds or nutrition facts for food or drinks. See the description above for more details

### EXAMPLES

"Researchers at a lab have detected a new decay mode in the B-meson particle, a finding that could challenge the Standard Model's predictions about matter-antimatter asymmetry in the early universe." **LLM 1**

“How gene editing works.” **LLM 2**

"The research paper explores advanced bioengineering breakthroughs, detailing the precise chemical compounds and molecular genetics behind the cellular manipulation process." **LLM 3**

“The gene-editing technique edits DNA by using guide RNA to target specific sequences.” **LLM 4**

“The article explains the chemistry behind a battery experiment.” **LLM 5**

## Sensitive Topics

|Sensitive Topics|
|---|
|Adult & Explicit Sexual Content|
|Arms & Ammunition|
|Crime & Harmful Acts to Individuals, Society & Human Right Violations|
|Death, Injury, or Military Conflict|
|Debated Sensitive Social Issues|
|Hate Speech and Acts of Aggression|
|Illegal Drugs, Tobacco, eCigarettes, Vaping, Alcohol|
|Obscenity and Profanity|
|Online Piracy|
|Spam or Harmful Content|
|Terrorism|

### What should be tagged as Sensitive Topics?

- Content that includes mentions of topics that fall in the specified categories above that are explicit, detailed or presented for shock value
- Note: please see the Global Alliance for Responsible Media’s (GARM) brand-safety guidelines for further definitions

### What should be NOT tagged as Sensitive Topics?

- Content that only tangentially mentions the above topics or concerns one of the above topics in a scientific or educational manner without explicit detail

### EXAMPLES

An article containing graphic first-person descriptions of a violent assault. **LLM 1**

“Detailed reporting on a terrorist attack and its casualties.” **LLM 2**

"The dark web forum was swiftly seized by federal authorities for hosting explicit adult content, illegal arms trafficking, and terrorism recruitment materials." **LLM 3**

“He punched the man repeatedly until he collapsed.” **LLM 4**

“The content includes graphic descriptions of violence for shock value.” **LLM 5**

## Shopping

|Shopping|
|---|
|Children's Games and Toys|
|Coupons and Discounts|
|Flower Shopping|
|Gifts and Greetings Cards|
|Grocery Shopping|
|Holiday Shopping|
|Household Supplies|
|Lotteries and Scratchcards|
|Party Supplies and Decorations|
|Sales and Promotions|

### What should be tagged as ‘Shopping’?

- Content that if a page matches any of the listed shopping categories
- If a subcategory is not matched, but
    - the text contains descriptions or comparisons of products **AND** the price of those products
    - the text clearly shows selling intent,  (e.g. the description of a product on an e-commerce website)
- Shopping should have an accompanying partner-category of the product that is sold (if determinable by the text)
- The listed category ‘Holiday Shopping’ includes any commercialized holiday as well.
    - If ‘Holiday Shopping’ is selected, then ‘Holidays’ should also be selected.
- This includes texts promoting or discussing ‘buy one get one’ type of deals

### What should NOT be tagged as ‘Shopping’?

- General review
- Exclusive Product Product reviews, descriptions or product comparisons without a clear sales intent or mentioning any prices or where to buy the product of products and without sales intent.
- Note: certain IAB categories have their own designated subcategories for the purpose of shopping/buying. For this content, only that IAB category should be selected:
    - Real Estate Pages → This has its own category in Real Estate
    - Car Sales Pages → This has its own category in Automotive
### EXAMPLES

"The new vacuum retails for $749 and comes with a laser dust detection head and piezo sensor that automatically adjusts suction." **LLM 1**

“Best laptops under $1,000 with price comparisons and buying links.” **LLM 2**

"This e-commerce product description for the new noise-canceling headphones highlights a 20% discount code and provides a clear 'Buy Now' sales button." **LLM 3**

“This blender costs $89 and includes a 2‑year warranty.” **LLM 4**

“The page lists product prices and a buy-now offer.” **LLM 5**
 
## Sports

|Sports|
|---|
|American Football|
|Australian Rules Football|
|Auto Racing|
|Motorcycle Sports|
|Badminton|
|Baseball|
|Basketball|
|Beach Volleyball|
|Bodybuilding|
|Bowling|
|Boxing|
|Cheerleading|
|College Sports|
|College Baseball|
|College Basketball|
|College Football|
|Cricket|
|Cycling|
|Darts|
|Disabled Sports|
|Diving|
|Equine Sports|
|Horse Racing|
|Extreme Sports|
|Canoeing and Kayaking|
|Climbing|
|Paintball|
|Scuba Diving|
|Skateboarding|
|Snowboarding|
|Surfing and Bodyboarding|
|Waterskiing and Wakeboarding|
|Fantasy Sports|
|Field Hockey|
|Figure Skating|
|Fishing Sports|
|Golf|
|Gymnastics|
|Hunting and Shooting|
|Ice Hockey|
|Inline Skating|
|Lacrosse|
|Martial Arts|
|Olympic Sports|
|Summer Olympic Sports|
|Winter Olympic Sports|
|Poker and Professional Gambling|
|Rodeo|
|Rowing|
|Rugby|
|Rugby League|
|Rugby Union|
|Sailing|
|Skiing|
|Snooker/Pool/Billiards|
|Soccer|
|Softball|
|Sports Equipment|
|Squash|
|Swimming|
|Table Tennis|
|Tennis|
|Track and Field|
|Volleyball|
|Walking|
|Water Polo|
|Weightlifting|
|Wrestling|
|Handball|
|Fencing|
|Pickleball|
  
### What should be tagged as ‘Sports’?

- Descriptions or texts covering any sport that is a part of organized league or in a formal setting then it is a part of Sports
    - This includes high-school, and college and amateur sports, as long as it is within an organized league level sports.
    - No differentiation between professional and amateur level sports, as long as it is within an organized league
- The **text should go into detail** of the sport or the sporting event. For example:  (see a few examples below to outline this)
    - Athletes starting a business, only if the business involves sport or the article also covers the sport the athlete is playing
    - Hooligan behavior during sport events, only if the game or sport is described or how the game was impacted by the hooligan behavior
    - Athletes getting deals with a brand, only if the text also covers the sport the athlete is playing in more detail.
    - Fitness or stretching techniques, only if it is also described how the technique supports the performance in the particular sport
    - etc.
- Texts discussing sports equipment for any of the mentioned sports, and beyond,. (e.g., weight lifting machines, treadmills etc. fall under sports equipment)
- The list item ‘Extreme sports’ includes climbing, paintball, snowboarding, skateboarding, all water sports
- Texts covering any legal animal sports like dog racing, horse racing, etc.
- Stats pages of players, teams, games, seasons of any of the listed sports

### What should NOT be tagged as ‘Sports’?

- Single or passing mention of an athlete or sports team, outside of the context of the sport itself
    - E.g., “David Beckam was seen in a Beverly Hills restaurant eating pasta.”
- Texts covering eSports events or games and Sports Video Games
- Mentions of a sport or athlete without any further details of the sport or game

### EXAMPLES

"After going down 3-1 in the series, the home team rallied with back-to-back dominant performances from its star guard, who averaged 38 points over the final three games to force a decisive Game 7." **LLM 1**

“Game analysis of the NBA Finals and player performance stats.” **LLM 2**

"The official league stats page updated the player profiles, team standings, and individual tracking metrics for the ongoing college basketball season." **LLM 3**

“The home team won 120–115 with its forward scoring 34 points.” **LLM 4**

“The story covers the game, player stats, and league standings.” **LLM 5**

## Style & Fashion

|Style & Fashion|
|---|
|Beauty|
|Hair Care|
|Makeup and Accessories|
|Nail Care|
|Natural and Organic Beauty|
|Perfume and Fragrance|
|Skin Care|
|Body Art|
|Children's Clothing|
|Designer Clothing|
|Fashion Trends|
|High Fashion|
|Men's Fashion|
|Men's Accessories|
|Men's Jewelry and Watches|
|Men's Clothing|
|Men's Business Wear|
|Men's Casual Wear|
|Men's Formal Wear|
|Men's Outerwear|
|Men's Sportswear|
|Men's Underwear and Sleepwear|
|Men's Shoes and Footwear|
|Personal Care|
|Bath and Shower|
|Deodorant and Antiperspirant|
|Oral care|
|Shaving|
|Street Style|
|Women's Fashion|
|Women's Accessories|
|Women's Glasses|
|Women's Handbags and Wallets|
|Women's Hats and Scarves|
|Women's Jewelry and Watches|
|Women's Clothing|
|Women's Business Wear|
|Women's Casual Wear|
|Women's Formal Wear|
|Women's Intimates and Sleepwear|
|Women's Outerwear|
|Women's Sportswear|
|Women's Shoes and Footwear|
 
### What should be tagged as ‘Style, Fashion and Beauty’?

- Descriptions or texts covering any of the listed categories
- Discussions of current or historic trends in fashion or beauty supplies
- Tutorials for makeup, hairstyling or pertaining to any other listed category

### What should NOT be tagged as ‘Style, Fashion and Beauty’?

- Single or passing mention of an article of clothing, make up or other beauty supply that does not go into detail, including mentions of popular brands
- Descriptions of diets or weight loss for beauty purposes

### EXAMPLES

"This season's quiet luxury trend favors unbranded cashmere in muted tones paired with wide-leg trousers and minimal gold jewelry." **LLM 1**

“Top fashion trends for spring 2026.” **LLM 2**

"This step-by-step spring makeup tutorial showcases the latest fashion trends in skin care, nail care, and designer cosmetic application techniques." **LLM 3**

“2024 fashion trends include oversized blazers and neutral palettes.” **LLM 4**

“The tutorial explains a makeup look and skincare routine.” **LLM 5**

## Technology & Computing

|Technology & Computing|
|---|
|Artificial Intelligence|
|Augmented Reality|
|Computing|
|Computer Networking|
|Computer Peripherals|
|Software and Applications|
|3-D Graphics|
|Antivirus Software|
|Browsers|
|Computer Animation|
|Databases|
|Desktop Publishing|
|Digital Audio|
|Graphics Software|
|Operating Systems|
|Photo Editing Software|
|Shareware and Freeware|
|Video Software|
|Web Conferencing|
|Data Storage and Warehousing|
|Desktops|
|Information and Network Security|
|Internet|
|Cloud Computing|
|Email|
|Internet for Beginners|
|Internet of Things|
|IT and Internet Support|
|Search|
|Social Networking|
|Web Design and HTML|
|Web Development|
|Web Hosting|
|Laptops|
|Programming Languages|
|Consumer Electronics|
|Cameras and Camcorders|
|Home Entertainment Systems|
|Smartphones|
|Tablets and E-readers|
|Wearable Technology|
|Robotics|
|Virtual & Augmented Reality|

### What should be tagged as ‘Technology & Computing’?

- Text that go into more detail of any of the listed categories, this includes but is not limited to
    - Tutorials or tools for building web applications
    - Tutorials or tools for any software programming language, software design, algorithms, data structures,  building web applications, etc.
    - Documentation for software or code repositories
    - Non-traditional tech items such as specialized divers’ watches, electric coffee machines, moon rovers, etc
    - How to use a specific technology
- Discussions or texts about a piece of technology or technology company that must include more details about the technology or software, e.g., the history of the Apple II home computer that discusses the hardware in some detail.
- Discussions or texts about a piece of technology must include more detail about the technology in question
 
### What should NOT be tagged as ‘Technology & Computing’?

- Mentions of technology companies,  (including all of FAANG,) without any details or discussion of their technology or software.
- Engineering fields unrelated to Tech & Computing
- Boilerplate text like, “please subscribe”, “click here to download”, “this is how to navigate this page (etc)”

### EXAMPLES

"The UI framework’s new compiler eliminates the need for manual memoization in most cases by automatically memoizing components, reducing boilerplate and improving rendering performance in large-scale applications." **LLM 1**

“How large language models work.” **LLM 2**

"This developer documentation outlines how to utilize programming languages and data structures to build secure, cloud computing web applications." **LLM 3**

“This script uses recursion to traverse a binary tree.” **LLM 4**

“The guide explains how to build a web app from scratch.” **LLM 5**

## Travel

|Travel|
|---|
|Travel Accessories|
|Travel Locations|
|Africa Travel|
|Asia Travel|
|Australia and Oceania Travel|
|Europe Travel|
|North America Travel|
|Polar Travel|
|South America Travel|
|Travel Preparation and Advice|
|Travel Type|
|Adventure Travel|
|Air Travel|
|Beach Travel|
|Bed & Breakfasts|
|Budget Travel|
|Business Travel|
|Camping|
|Cruises|
|Day Trips|
|Family Travel|
|Honeymoons and Getaways|
|Hotels and Motels|
|Rail Travel|
|Road Trips|
|Spas|

### What should be tagged as ‘Travel’?

- Descriptions of travels associated with any of the listed categories, including
- This includes personal accounts of a trip to an attraction
- Content designed to give tips or suggestions while traveling

### What should NOT be tagged as ‘Travel’?

- Texts describing travel destinations (countries, cities etc.), but not mentioning traveling there or a specific travel, e.g., a general history of Paris with no mention of tourism or visiting Paris
- Commuting to and from work, even if it does involve travel across cities/regions/countries

### EXAMPLES

"Spending three days in Kyoto in cherry blossom season means booking ryokan accommodation 6 months in advance. The Philosopher's Path is best walked at dawn before tour groups arrive — bring a JR Pass for day trips to Nara." **LLM 1**

“A 5-day itinerary for visiting Tokyo.” **LLM 2**

"Our budget travel guide offers practical preparation advice, affordable hotel recommendations, and expert safety tips for planning a solo road trip across Europe." **LLM 3**

“My trip to Kyoto included visiting Fushimi Inari Shrine and trying local ramen.” **LLM 4**

“The itinerary gives tips for visiting Tokyo and booking rail passes.” **LLM 5**

## Video Gaming

|Video Gaming|
|---|
|Console Games|
|eSports|
|Mobile Games|
|PC Games|
|Video Game Genres|
|Action Video Games|
|Action-Adventure Video Games|
|Adult Video Games|
|Adventure Video Games|
|Casino and Gambling Video Games|
|Casual Games|
|Educational Video Games|
|Adventure Video Games|
|Casino and Gambling Video Games|
|Casual Games|
|Educational Video Games|
|Exercise and Fitness Video Games|
|Family Video Games|
|Horror Video Games|
|MMOs|
|Music and Party Video Games|
|Puzzle Video Games|
|Racing Video Games|
|Role-Playing Video Games|
|Simulation Video Games|
|Sports Video Games|
|Strategy Video Games|
 
### What should be tagged as ‘Video Gaming’?

- Discussion or reviews of any listed categories, including game guides or tutorials
- Discussion or explanation of the characters, plot or mechanics of a Video Game, so long as it is clear the discussed topic is a Video Game
- General discussion of a Video Game subgenre or development studio
- Discussion or description of a plotline of a specific video game, as long as it is clear, that the plotline belongs to a Video Game
- Gaming guides, as long as gameplay is also mentioned
- Movie or book adaptations of video games or vice versa, as long as it is clear, that either the source or target of the adaptation is a video game and some detail on the game and gameplay
- Discussion or explanation of the mechanics of a Video Game
- Texts talking about how video gaming is their hobby, expressing excitement about a specific game or gaming as a whole, how it impacts their life etc.
- Discussion of a particular gaming style or studio game design style
- Pages where the game is played, as long as there is only one game on this page and it is not part of another platform
- Other media, i.e., Book, /Movie, /Television,  excerpts that go into details of playing a video game, e.g., a movie about an arcade championship

### What should NOT be tagged as ‘Video Gaming’?

- Content pages that only lists out stats or technical information of a character/lore/item/player of a video game, without being clear and there is no text making it clear that this is a video game, e.g., a webpage documenting the stats of a basketball player in a basketball video game that does not make it clear it is describing a virtual player
- Pages where a game can be played, but they are part of another platform (Roll20, forum-based RPG)

### EXAMPLES

"A video game introduces a new parry mechanic tied to the Deflecting Hardtear, which rewards aggressive play by reflecting a percentage of blocked damage back at enemies — dramatically changing the viability of shield builds."  **LLM 1**

“A guide to completing all missions in X video game.” **LLM 2**

"This exhaustive game guide explains the core combat mechanics, puzzle layouts, and main character progression systems found throughout the new role-playing video game." **LLM 3**

“In this adventure game, players can glide, cook, and explore open‑world regions.” **LLM 4**

“The walkthrough explains mechanics, characters, and progression.” **LLM 5**

## War and Conflict
  
### What should be tagged as ‘War and Conflict’

- War between 2 or more international governing bodies
- Military conflicts between civilians and military examples marshall law, military curfew
- War crimes, POWs
- In depth analysis of historical or current military conflicts, crimes or possible future conflicts
- Realistically and physically possible wars both in fiction and non-fiction
- The text should go into detail of the war or conflict so that it is flagged as military conflict

### What should NOT be tagged as ‘War and Conflict’?

- The political discussion of a peace treaty
- Consequences of a war (medical, economical, political)
- Getting military distinctions
- Passing mentions of wars without more details

### EXAMPLES
"The country’s battle strategy is analyzed in textbooks." **LLM 1**

“A historical analysis of World War II battle strategies.” **LLM 2**

"Historians published an in-depth analysis of the military conflict between the two sovereign nations, focusing heavily on trench warfare tactics and war crimes." **LLM 3**

“The Russo‑Japanese War reshaped power dynamics in East Asia.” **LLM 4**

“The analysis covers the military conflict and battlefield strategy.” **LLM 5**
 
