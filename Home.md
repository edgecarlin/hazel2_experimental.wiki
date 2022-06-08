Welcome to the hazel2_experimental wiki!


Algunos de los comandos de Git básicos son:
```
#EDGAR: photospheres must be first lower and unique, stray atms should be always last higher,
                        #and I guess chromospheres can be alone and as many as desired
                        if (self.atmospheres[atm].type == 'straylight'):
                            #EDGAR:these are stray synthesis routines(no stokes_out and are type 'straylight').
                            #A programmer dies every minute in the world trying to distinguish among
                            #"synthesize" object-oriented routines. Let us have a minute of silence for them.
                            stokes, error = self.atmospheres[atm].synthesize(nlte=self.use_nlte) 
                            print('stray')
                            if (error == 1):
                                raise 
                            stokes += (1.0 - self.atmospheres[atm].parameters['ff']) * stokes_out                            
                        else: 
                            #EDGAR: this looked all like SIR synthesis stuff because the first parameter is mandatory in SIR synthesize
                            #BUT Where is then the synthesis for chromospheres??
                            if (k == 0): 
                                #k=0 is the lower atmosphere, either a PHOTOSPHERE or a CHROMOSPHERE in my tests                               
                                if (self.use_analytical_RF):#this calls always a photosphere with RF
                                    stokes, self.rf_analytical, error = self.atmospheres[atm].synthesize(stokes_out, returnRF=True, nlte=self.use_nlte)
                                    print('photo a')
                                else:
                                    #EDGAR:
                                    #BIG BUG detected?: the routine for chromospheres was working with syntaxis of a routine for photospheres
                                    #which was very confusing considering the many calls to different synthesize routines/methods                                     
                                    #stokes, error = self.atmospheres[atm].synthesize(stokes_out, nlte=self.use_nlte) #OLD
                                    stokes, error = self.atmospheres[atm].synthesize(stokes=stokes_out, nlte=self.use_nlte)#NEW
                                    #this line calls HAZEL
                                    print('photo b')#EDGAR DELETE
                            else: #It should be a CHROMOSPHERE #CHECK            
                                tmp, error = self.atmospheres[atm].synthesize(stokes=stokes_out,nlte=self.use_nlte)
                                print('chromo yes')#EDGAR DELETE
                                stokes += tmp

```