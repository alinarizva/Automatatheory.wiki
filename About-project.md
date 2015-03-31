# Overview
AutomataTheory - a software product designed to improve the quality of the learning process. Using this program will help to achieve better results both for students and teachers.  
To make the educational process complete enough, student should pass three phases of study:

1. Theoretical training.  
Includes listening / viewing of lectures, teaching aids, attend classes to gain knowledge on the level of understanding.
2. Practical training.  
Includes practical tasks and problem solving on the subject passed to gain knowledge on the level of reproduction.
3. Control of knowledge.  
Includes execution of tests or examinations in order to ensure that the student has learned and correctly understood the material needed to be monitored.

AutomataTheory consist of three program modules,each of which solves one of the learning objectives. 

# Structure
Generalizations, the structure of the project shown at figure
![](https://cloud.githubusercontent.com/assets/11041617/6910366/6d86957c-d75a-11e4-8368-a19d63bbcabe.png)  

  Thus, the educational system consists of three parts: lecture, laboratory and practical modules, each of which fulfills its educational function. Module are atomic, i.e. if desired, each of them can be used separately and independently from each other, but there is an interface that unites them and makes navigating between them is transparent to the user.

##Lecture module
Purpose: demonstration lecture materials students.      
* Consists of a platform that allows to upload and edit lectures in .html format and list of lectures.    
* Navigation is performed with an interactive table of contents. 
* Each lecture is associated with the current test subjects, and, if available, with practical work.

**List of available lectures:**    

1. Abstract machines.
2. Structural machines.
3. Operator scheme algorithms. The firmware.
4. Synthesis firmware machine on the graph-scheme of algorithm.
5. The matrix realization of the firmware machine.
6. The programmable logic arrays.

## Practical module
Purpose: To provide students the opportunity to test in practice the theoretical knowledge and provide practical skills of work with abstract Mealy and Moore machines.

Tasks:

1. Construction of abstract machines in different variations, such as the type of machine, its representation (graphical or tabular) of various configurations (or are not completely certain machines).
2. Ability to conduct various operations and transformations over abstract automata presented a set of practical work, relevant work performed by students of the University of Information Technologies in the process of studying the discipline "Theory of Automata"
3. Enter the machine in one of three ways: manual entry using a special form, the generation of random machine with the given parameters, automatic loading from a text file.
4. Save the results of work in the form of raster or vector graphics in text format in the format of an electronic document.
5. Automatic report generation as a result of the practical work done in a given format by the user.
A set of practical work as part of a training system includes practical exercises on the following topics:
  * Transposition abstract Mealy and Moore.
  * Minimizing abstract Mealy and Moore.
  * The canonical method of structural synthesis

The developed software makes the process of studying the discipline more effective and easier in many respects it provides a visual process, the maximum partition transformations machines on elementary operations and the availability of detailed comments to each step of the work.

## Control module
Purpose: control and self-test students' knowledge.

Consists of a platform for testing, allows you to upload and edit tests in the format .tht and tests the relevant topics of lectures.

Features:

1. Maintain statistics on users and tests.
2. References and links to lecture materials on the results of the test.
3. Provides interactive jobs
4. Protected against hacking

#Publications & notififications
* Rizvanova A.R. The training system for laboratory works on the course "Automata Theory"   
Proceedings of the youth section of "Information Technology" under the XXI Scientific and Technical Conference "Telematics - 2014". - St. Petersburg, 2014. - P. 46-48. - ISBN 978-5-7577-0455-5. Article reviewed Russian

* Rizvanova A.R. "Interactive training system for practical works on the course "Automata Theory""   
VI Scientific and Practical Conference of Young Scientists "Computational Systems and Networks (Mayorovskie reading)." St. Petersburg. 12/11/2014  - Presentation
