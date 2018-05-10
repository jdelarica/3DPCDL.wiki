## Gantt Diagram
This section presents the structure of the project, tasks to overcome, a Gantt diagram with the temporary planning and, in addition, the incidents that arose during its execution.

The project was divided into four main work packages being the database implementation, the neural network implementation, the network evaluation and the documentation. Dates estimations were made at the beginning of the project. However, as the time went by and the project was progressing, some adjustments had to be made with the aim of delivering the project in time and obtaining the desired results.

 <img src="https://github.com/jdelarica/3DPCDL/blob/master/images/gantt.png" width="55%"/>

## Incidents and Delays
As mentioned above, as the project was progressing, some difficulties and incidences were found, which delayed the desired delivery date and led to a non-completion of the original work plan. However, the delay was necessary in order to obtain the yearned results.

First, one of the main difficulties encountered during the project was the database generation. The first idea was to compute the database from scratch. Nevertheless, a provided database was remodeled in order to reuse it, making it quite bigger so the NN had enough input data for both the training and testing stages. The main data consisted of 595 PLY point clouds, and two files in order to enlarge the database: a matches dictionary containing all the matches whether they were true or false, and a keypoints dictionary with all the key points from all the point clouds. All in all, the generation of the database took more time than expected, as the whole database was meant to be finished in October. The first idea was the scripts be computed in Matlab, although it was decided due to different reasons, as the learning of a new programming language, not to compute it in Matlab but in Python, which would ease the following network computation. That was an important decision, which was one of the main reasons why the database computation took longer. 

To begin, python basics had to be studied, in order to compute a whole Python script. Then, the generation of the whole database took almost one week to compute. To make sure the script worked properly, two different datasets were computed. One test was made with only 64k matches, which took one day to compute. Then, the whole database with approximately 400k matches, which took four days to compute.

The second main difficulty found along the project was the computation of the NN, as the database had to be adapted in order to be able to read it as the neural network’s input. The whole project was being developed using TensorFlow, although it had finally been decided to use Pytorch to develop it, which delayed a bit the project, as the NN had to be remodeled to be able to compute it using this framework.

The last difficulty in terms of time was the combination of the project development with a full-time job, which also delayed the original plan

## Quick navigation:

<a href="https://github.com/jdelarica/3DPCDL/wiki/About">
   <img src="https://github.com/jdelarica/3DPCDL/blob/master/images/questionmark.png" width="15%"/>
</a>
<a href="https://www.paypal.me/USERNAME/">
   <img src="https://github.com/jdelarica/3DPCDL/blob/master/images/introduction.png" width="15%">
</a>
<a href="https://github.com/jdelarica/3DPCDL/wiki/Project-Plan">
<img src="https://github.com/jdelarica/3DPCDL/blob/master/images/calendar.png" width="15%">
</a>
<a href="https://www.paypal.me/USERNAME/">
<img src="https://github.com/jdelarica/3DPCDL/blob/master/images/engranaje.png" width="15%">
</a>
<a href="https://www.paypal.me/USERNAME/">
<img src="https://github.com/jdelarica/3DPCDL/blob/master/images/result.png" width="15%">
</a><br>
