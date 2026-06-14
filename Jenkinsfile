// create a pipeline
// try catch error blovk
// it will retry code for 3 times
// add wait time after each try
// if all retries failes then print 'All retries failed"
pipeline {
    agent any
    stages{
        stage('testcode'){
            steps{
            script{
                int maxRetries = 3
                int retries = 0  //retry 3 times 0,1,2
                boolean success = false 
                //success =false meams code has not been executed, so retry
                while(!success && retries < maxRetries)
                {
                    try{
                        sh 'mn test'  //risky code that may fail
                        success = true //if code executes succesfully, set success to true and exit loop
                    }
                    catch(Expression e){
                        retries++
                        if(retries < maxRetries){
                            println("Retry ${retries} failed. waiting before next retry...")
                            sleep(time:10, unit: 'SECONDS')
                        }
                    }
                }
                if(!success){
                    echo "all retries failed"
                }
            }


            }
        }
    }
}