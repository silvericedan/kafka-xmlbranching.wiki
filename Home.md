Welcome to the kafka-xmlbranching wiki!

In this project we have the requirement to read an xml formatted input message.

Create the app:

Go to [Spring Initializr](https://start.spring.io/) and select this options

<img width="1400" alt="Screen Shot 2021-07-02 at 12 43 28" src="https://user-images.githubusercontent.com/47505345/124300388-e6afdf00-db34-11eb-9ed1-1a70e956ba39.png">

Spring or confluent doesn't have a xml deserializer, but in this case we have two approaches
Look for:
- Compatible Kafka Serializers
- Library support (example: for parsing xml and then converting to Java object)

Consider that most commonly used message exchange formats are:
- JSON
- AVRO
- Protocol Buffers

We add the practice-resources folder and the schema folder [in this commit.](https://github.com/silvericedan/kafka-xmlbranching/commit/095a80401fadafe8406c569fc9392690a6b19c99)

Steps to create a solution:
1. Create a Data Model
2. Create the business logic
3. Define Input-Output Channels
4. Create Binding Interface
5. Create Listener Method

We will add this plugin to generate the needed classes:

<img width="838" alt="Screen Shot 2021-07-05 at 10 29 11" src="https://user-images.githubusercontent.com/47505345/124478783-ea817280-dd7b-11eb-8c29-1afdc4afb7e5.png">

This plugin will read the schema files from "/source" location, and will generate clases inside "/packageName"

Add all the [needed dependencies.](https://github.com/silvericedan/kafka-xmlbranching/commit/16c98e06eae224050199b8c3e5d8016679e0cb26)

And compile Maven to generate the classes:

<img width="1043" alt="Screen Shot 2021-07-05 at 11 27 44" src="https://user-images.githubusercontent.com/47505345/124486840-641d5e80-dd84-11eb-9b21-4941575b9683.png">

Now for being able to import this new generated classes we need to do this

I'm using Maven (SpringBoot application) the solution is:

1. Right click project folder
2. Select Maven
3. Select Generate Sources And Update Folders
Then, Intellij automatically import generated sources to project.

<img width="1440" alt="Screen Shot 2021-07-05 at 11 58 31" src="https://user-images.githubusercontent.com/47505345/124490449-78fbf100-dd88-11eb-8e8a-629da0a1a441.png">

Then we [create the binding interface and data model for the created order](https://github.com/silvericedan/kafka-xmlbranching/commit/2f9ed35df25870a082984d7498bd83c43f2d2c49)

Finally, we create the Listener.

For that, we will need first to [add confluent kafka streams dependency](https://github.com/silvericedan/kafka-xmlbranching/commit/f881fd910a2a98e9119528eeaa83d2d852734e04).

Reload Maven.

Then we will [create configs classes and Listener service.](https://github.com/silvericedan/kafka-xmlbranching/commit/ceab5990063bf8ced230a95f985c8a49c5291eb4)

Finally [i added some comments to explain how the Listener works](https://github.com/silvericedan/kafka-xmlbranching/commit/78178cd69f71fd0b2521378f9f4d59c131d58102)
