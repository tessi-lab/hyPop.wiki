This page explains who to integrate HyPop, version 0.2.3.0 on your project, with a "Hello World" example.  

First, note that the difficulty to integrate HyPop on your library will also depend on the architecture of your application. Especially on how easy or hard it is that change the value of the parameters that you are locking for. 

The sources used in this example are in the package _io.tessilab.oss.hypop.helloworld_ since the version 0.2.3.1 (not already published on maven, make a git clone to have it) 
 
## The Hello World class

We will start with a very simple example of HyPop use (so simple that it is a little stupid). For this example we will use a parametrized "Hello World" class. The class code is :

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```java
/*
 * Copyright 2017 Tessi lab.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.tessilab.oss.hypop.helloworld;

import java.io.PrintStream;

/**
 * The hello world example. This class will display : 
 * <p> 
 *  "Hellow world. This is HyPop"
 * <p> 
 * Or another things depending on the parameters passed to the constructor
 * @author Andres BEL ALONSO
 */
public class HelloWorld {
    
    private final String target;
    private final String source;
    private final PrintStream output;
    
    /**
     * 
     * @param target The target of the hellow. In "Hellow world. This is HyPop" 
     * this should be equal to "world"
     * @param source The element that says hello. In "Hellow world. This is HyPop" 
     * this should be equal to "hello"
     * @param printStream  The channel to print the message. If we want to print 
     * on the standard output, this parameter should be System.out
     */
    public HelloWorld(String target, String source, PrintStream printStream) {
        this.output = printStream;
        this.target = target;
        this.source = source;
    }
    
    /**
     * Prints the parametrized message into the specified output
     */
    public void printHelloWorld() {
        output.println("Hello " + target + ". This is " + source + ".");
    }
    
    
}

```

This class simply prints "Hello World. This is HyPop" when printHelloWorld is called, if the parameters target and source are equals to "World" and "HyPop". This values are set in the constructor, so change it during the execution will be easy. 

The goal of this example will be to find the good combination of target and source value to print "Hello World. This is HyPop". The difficulty for HyPop will be that target and source variables could have other values, like "Fred" or "cow", producing undesired outputs like "Hello cow. This is Fred. 

So to solve this "problem" we will learn HyPop how to : 
* Create different instances of HelloWorld class.
* Know that he has found the correct (best) values of source and target values. 

## Using Hypop

To do this two things we will need to : 
* Implement the class ProcessInterface 
* Extend the class ProcessResult
* Create a new main

### Implementing ProcessInterface
In this class, that I called  HellowWorldInterface we will need to implement three methods : 
* **computeIt** : The method that will be called by HyPop to execute the goal to optimize. In this method we will indicate to HyPop how to call HellowWorld (yeah, because HyPop does not know how to execute a dummy hello world)
* **createInputParameters** : This method is the entry point of the parameters that will be optimize. This method will be only called by HyPop one time at the beginning. Here we will indicate what are the different parameters of our problem. In this example we will have the two parameters ( the source and target) that will be considerate as nominative parameters. We also have the indicate the different values than these parameters can take. 
* **createResult** : This method simply creates a process result from a database result. This will be useful when the execution of one thread is going to run Hello World with some parameters that have been already computed. To make it easier to implement, the best is to create a new constructor on our version of ProcessResult. 

So the code can be like this : 

```
/*
 * Copyright 2017 Tessi lab.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.tessilab.oss.hypop.helloworld;

import io.tessilab.oss.hypop.extinterface.ProcessInterface;
import io.tessilab.oss.hypop.parameters.ParameterName;
import io.tessilab.oss.hypop.parameters.execution.ExecutionParametersSet;
import io.tessilab.oss.hypop.parameters.input.InputParametersSet;
import io.tessilab.oss.hypop.parameters.input.NominativeInputParameter;
import io.tessilab.oss.hypop.results.ProcessResult;
import io.tessilab.oss.hypop.results.saver.SaverAnswer;
import java.io.PrintStream;
import java.util.HashMap;
import java.util.Map;

/**
 *
 * @author Andres BEL ALONSO
 */
public class HelloWorldInterface implements ProcessInterface{
   
    // The config class. This class simply instanciated the HelloWorldInterface, 
    // and it is used by the main to create it
    public static class Config extends ProcessInterface.Config {

        @Override
        protected ProcessInterface build() {
            return new HelloWorldInterface();
        }
        
    }
    
    // The class to easily retrieve the Hello World message        
    public static class MyPrintStream extends PrintStream {
        
        private String lastPrintedString;
        
        public MyPrintStream() {
            super(System.out);
        }

        @Override
        public void println(String x) {
            // first we print
            super.println(x);
            this.lastPrintedString = x;
        }

        public String getLastPrintedString() {
            return lastPrintedString;
        }
        
        
    }

    @Override
    public ProcessResult computeIt(ExecutionParametersSet params) {
        // We retrieve the parameters that will be use during this execution
        String target = (String) params.getExecParameter(new ParameterName("target")).getValue();
        String source = (String) params.getExecParameter(new ParameterName("source")).getValue();
        HelloWorld helloWorld;
        // We instanciate hello world with the specified values
        MyPrintStream printStream = new MyPrintStream();
        helloWorld = new HelloWorld(target, source, printStream); // Here we use our printStream to retrieve the result
        //We execute hello world
        helloWorld.printHelloWorld();
        // We retrieve the printed result
        String msg = printStream.getLastPrintedString();
        // We build the builded process result
        HelloWorldResult res = new HelloWorldResult(msg, params);
        return res;
    }
    

    @Override
    public InputParametersSet createInputParameters() {
        // In this method we create the parameters one by one
        Map<String,String> sourceValues = new HashMap<>();
        sourceValues.put("HyPop", "HyPop"); // The target value
        // Other different values to make the problem more interesting
        sourceValues.put("Jean", "Jean");
        sourceValues.put("your father", "your father");
        sourceValues.put("Fred", "Fred");
        sourceValues.put("Natasha", "Natasha");
        // This paremeter is a nominative one because 
        NominativeInputParameter<String> sourceParameter = new NominativeInputParameter<>(new ParameterName("source"), sourceValues);
        
        //The second parameter
        // We do exactly the same than in the first parameter
        Map<String,String> targetValues = new HashMap<>();
        targetValues.put("World", "World");
        targetValues.put("chicken","chicken");
        targetValues.put("cow", "cow");
        targetValues.put("Tom", "Tom");
        targetValues.put("Milda", "Milda");
        NominativeInputParameter<String> targetParameter = new NominativeInputParameter<>(new ParameterName("target"),targetValues);
        
        //We create and we add the parameters to the output object
        InputParametersSet parameterSet = new InputParametersSet();
        parameterSet.addParameter(targetParameter);
        parameterSet.addParameter(sourceParameter);
        return parameterSet;
    }

    @Override
    public ProcessResult createResult(SaverAnswer jobDone) {
        // We just build a new process result with
        return new HelloWorldResult(jobDone);
    }
    
}

```

### Extending the class ProcessResult

After the execution we need a class to contain all the informations produced during the execution (okay, here there is only the output of the hello world, but it could be more.), the parameters used, etc. This class can be used to computed dynamically the score of the execution (like in this example) or save a score already computed (in the method computeIt of the ProcessInterface, for example).  

```Java
/*
 * Copyright 2017 Tessi lab.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.tessilab.oss.hypop.helloworld;

import io.tessilab.oss.hypop.parameters.ParameterName;
import io.tessilab.oss.hypop.parameters.execution.ExecutionParametersSet;
import io.tessilab.oss.hypop.results.ProcessResult;
import io.tessilab.oss.hypop.results.saver.SaverAnswer;
import java.util.HashMap;
import java.util.Map;

/**
 *
 * @author Andres BEL ALONSO
 */
public class HelloWorldResult implements ProcessResult<Double>{
    
    private final String printedMsg;
    // The source and target variables 
    private final String source;
    private final String target;
    private final String executionId;
    
    // it is always a good idea to pass to the process result the parameters that 
    // was used during the execution, but not essential
    public HelloWorldResult(String printedMsg, ExecutionParametersSet executionParameters) {
        this.printedMsg = printedMsg;
        // it will be necesary to save the parameters
        this.source = (String) executionParameters.getExecParameter(new ParameterName("source")).getValue();
        this.target = (String) executionParameters.getExecParameter(new ParameterName("target")).getValue();
        // another good idea idea is to use the job id provided by this method, in
        // order to be sure that we have an unique execution id
        this.executionId = executionParameters.getDescriptionParameters();
    }

    // The constructor used when the execution is not computed in this computer
    // but in another. In this case we also need to build a ProcessResult, but
    // with the the results of the database
    public HelloWorldResult(SaverAnswer jobDone) {
        // We expect to have to same fields thant the fields writed in the method
        // getResultInDBFormat in this method
        Map<String,Object> map = jobDone.getContent();
        this.printedMsg = (String) map.get("msg");
        this.source = (String) map.get("source");
        this.target = (String) map.get("target");
        this.executionId = (String) map.get("executionId");
    }

    @Override
    public Double getResultScore() {
        //The score of a result is 0 except when the printed message was the correct one
        return printedMsg.equals("Hello World. This is HyPop.")?1.0:0.0;
    }

    @Override
    public String getJobId() {
        // This is the string that will identify the execution on the database.
        // It will be necesary to create different id for different executions
        // ExecutionParamtersSet.getDescriptionParameters() is a good source
        return executionId;
    }
    
    @Override
    public Map<String, Object> getResultInDBFormat() {
        // The informations that will be saved in the database
        Map<String,Object> res = new HashMap<>();
        // We add the used parameters
        res.put("target", target);
        res.put("source", source);
        // We add the score
        res.put("score", this.getResultScore());
        // We add the the printed message
        res.put("msg", printedMsg);
        return res;
    }

    @Override
    public long getLongScoreRepresentation() {
        // In this case we simply cast or double score on a long one.
        // This function is used by another methods, and the implementation is 
        // not so trivial if the object representing the score is not a number.
        return this.getResultScore().longValue();
    }
    
}
```

### Executing everything

To execute HyPop we finally need to write a Main. For details of every part of this main, take a look on the javadoc ( https://tessi-lab.github.io/hyPop/latest/index.html ) or the architecture wiki page (coming soon!).

The main implementation is : 

``` java
/*
 * Copyright 2017 Tessi lab.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package io.tessilab.oss.hypop.helloworld;

import io.tessilab.oss.hypop.execution.ExecutionConfig;
import io.tessilab.oss.hypop.execution.ExecutionRun;
import io.tessilab.oss.hypop.execution.progress.ShutUpMonitoring;
import io.tessilab.oss.hypop.execution.stopCondition.MaxScoreStopCondition;
import io.tessilab.oss.hypop.parameters.control.AllConditionsMustBeTrue;
import io.tessilab.oss.hypop.parameters.managers.GridParametersManager;
import io.tessilab.oss.hypop.results.analyzer.NBetterResultsOutPrint;
import io.tessilab.oss.hypop.results.saver.ElasticSearchResultSaver;
import io.tessilab.oss.openutils.elasticsearch.ElasticSearchBaseData;
import io.tessilab.oss.openutils.locker.ElasticSearchDAO;

/**
 *
 * @author Andres BEL ALONSO
 */
public class HelloWorldMain {
    
    public static void main(String[] args) {
        // In this example will will use a database in the localhost, port 9300 
        // (the ElasticSearch default configuration)
        
        // The different variables
        String esType = "locks";
        String resultType = "result";
        ElasticSearchBaseData locksData = new ElasticSearchBaseData("helloworld", "127.0.0.1", 9300, "elasticsearch");  
        ElasticSearchBaseData saverData = new ElasticSearchBaseData("helloworld", "127.0.0.1", 9300, "elasticsearch");
        
        // The configuration of the execution
        ExecutionConfig config = new ExecutionConfig();
        
        //Here we set the support to lock the jobs, in this case ElasticSearch
        config.setLockerDao(new ElasticSearchDAO(esType, locksData));
        
        //We set the algorithm that will be use to select the parameters to execute
        config.setParametersManagerConfig(new GridParametersManager.Config(0)); // The parameter does not make sense in this context
        
        // We set the interface with hello world (the one we just writted before) 
        // to allow to the execution to run the hello world
        config.setProcessInterface(new HelloWorldInterface.Config());
        
        // Here we indicate to the execution that we want to stop the execution when
        // we reach the max score. Here the max score is 1.0, because as we have
        // implemented in the process result, this will only happen when we will
        // find the target hello world message
        config.setStopConditionConfig(new MaxScoreStopCondition.Config<Double>(1.0));
        
        // We indicate that after the execution we want to print the 10 best results
        // on the standard output
        config.setResultAnalyzerConfig(new NBetterResultsOutPrint.Config(10,System.out));
        
        // Here we simply did not add any filter to the parameters gived by the parameter manager. 
        config.setExecParamsFiltersConfig(new AllConditionsMustBeTrue.Config());
        
        //Here we indicate that we do not want any kind of monitoring
        config.setExecutionProgressConfig(new ShutUpMonitoring.Config());
        
        //Here we indicate that we are going to save the produced results in ElasticSearch
        config.setResultsSaverConfig(new ElasticSearchResultSaver.Config(saverData,resultType));
        ExecutionRun run = new ExecutionRun(config);
        // You can also execute this in a threadpool
        run.run();
    }
}

```

The output of the execution will be something like (with more or less entries depending on the number of the executions of Hello World HyPop has done) :

```
Result ranked #5 SCORE : 0.0 PARAMETERS : your father_cow_
Result ranked #4 SCORE : 0.0 PARAMETERS : HyPop_Tom_
Result ranked #3 SCORE : 0.0 PARAMETERS : Fred_Tom_
Result ranked #2 SCORE : 0.0 PARAMETERS : your father_chicken_
Result ranked #1 SCORE : 1.0 PARAMETERS : HyPop_World_
``` 
 
 
