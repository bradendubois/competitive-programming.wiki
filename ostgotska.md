        # Östgötska
        
        ID: ostgotska
        
        Difficulty: 1.7
        
        CPU Time: 1 second
        
        Memory: 1024 MB
        
        ## Solution
        
        For each word, increment a tally of words seen, and if it contains "ae", increment a tally of words containing "ae" seen. After all words are processed, if *ae* / *total* > 0.4, output "dae ae ju traeligt va", otherwise, "haer talar vi rikssvenska".        