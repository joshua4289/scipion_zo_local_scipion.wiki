Welcome to the scipion_zo_local_scipion wiki!

**clear_motioncor2queue.py:** removes bad messages from zocalo queue by just acknowledging them 

**generic_template.py:** makes a 2  node zocalo recipe out of  command to run and exit status of the command

**motioncorr2.py:** scipion commands are converted to zocalo messages (pw_run_protocol.py)
        
**scipion_consumer.py:** creates the DLS folder structure and consumes start scipion message from webapp
        ( made into OO style with MarkB)
         
**launch.py **- scipion code entry point launches everything "locally" through a zocalo consumer ( no submission    to cluster works only on the basis of producer-consumer where scipion produces and the consumer consumes all the messages AT the PROTOCOL level)

**start_services.py :** hacks to make it a service known to dials




 
 

 


