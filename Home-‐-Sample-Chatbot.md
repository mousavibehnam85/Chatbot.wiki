Welcome to the Chatbot Sample wiki!

     import nltk
     #nltk.chat.util is a module that contains utilities and classes for creating chatbots usually using chat class and reflections variable 
        #usually 
     #holds dictionary words and transformations, mapping pronouns of persons......
     from nltk.chat.util import Chat, reflections
     from nltk.tokenize import word_tokenize
     from nltk.corpus import stopwords

# If the word is lower case and not a stop word, it will join them with a space between the words   
     #Funcion to preprocess user input
     def preprocess_input(input_string):
         #Tokenize and remove stopwords
         tokens = word_tokenize(input_string)
         tokens = [word for word in tokens if word.lower() not in stopwords.words('english')]
         return '' .join(tokens)

# Define a set of pairs containing patterns and responses
     pairs = [
         [r"my name is(.*)", ["Hello, \1. How can I help you today?"]],
         [r"(what|who) (is|are) you?", ["I am a bot created to assist you."]],
         [r"(hi|hello|hey)", ["Hello, how can I help you today?"]],
         [r"quit", ["Goodbye, have a great day!"]],
     # Add more complex patterns and responses here
     ]

# Create the chatbot
     chatbot = Chat(pairs, reflections)
     #chatbot.converse() is one methode for starting a conversation

# Start conversation
    print("Hi, I'm the chatbot. Type 'quit' to exit.")
    while True: 
        user_input = input("You:")
        processed_input = preprocess_input(user_input)
        if processed_input.lower() ==  "quit":
            print("Ok, goodbye, have a nice day.")
            break
        response = chatbot.respond(processed_input)
        if response:
            print(f"{response}")
        else:
            print("But:I'm not sure how to respond to that.")

<img width="1050" alt="Screen Shot 2024-01-13 at 7 23 20 PM" src="https://github.com/mousavibehnam85/Chatbot/assets/154640858/1b605684-57df-46db-acaf-3335309220cf">
