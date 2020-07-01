programa
{
	
	funcao inicio()
	{
		 
		 inteiro vetor[5]={ 1,9,4,20,3}
		 

       para (inteiro i=0;i<5; i++)
        se (i== 4){
        escreva(vetor[i] ,"-")
        }senao{
        	escreva(vetor[i] ,"-")
        }
        para (inteiro y =0; y < 4; y++){
        para (inteiro x=0; x < 4; x++){

        	se (vetor[x] > vetor[ x + 1]){
        		inteiro aux = vetor [x]
        		vetor[x] = vetor [x+1]
        		vetor [x+1] = aux
        	}
        	
        }
	}

        escreva("\n   vetor ordenar     ")
        
       para (inteiro i=0;i<5; i++)
        se (i== 4){
        escreva(vetor[i] ,"-")
        }senao{
        	escreva(vetor[i] ,"-")
        }
       
        
	}
	

}
