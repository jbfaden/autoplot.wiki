# Jeremy's Autoplot Cookbook

## Here's an example script
This is one of the simplest Autoplot scripts you could write:

~~~~~
result= ripples(100)+mod(findgen(100),2)
plot( result )
~~~~~

![result image](https://github.com/jbfaden/autoplot/raw/master/exampleFile.png)

## Another example, showing how LvT is done

This script shows how the data is reformed to make a spectrogram with Time and LShell (sometimes called LvsT plot). This script shows how data is read in from two sources and combined.

![result image2](https://github.com/jbfaden/autoplot/raw/master/resources/20190222_212603.png =100x20))

~~~~~
reset()
 
tr= getParam( 'timerange', '2014-03', 'parameter timerange' )
 
monitor.setTaskSize(100)
monitor.started()
fdpu= getDataSet('https://rbsp-ect.newmexicoconsortium.org/data_pub/rbspa/rept/level3/pitchangle/$Y/rbspa_rel03_ect-rept-sci-L3_$Y$m$d_v$(v,sep).cdf?FPDU', tr, monitor.getSubtaskMonitor(0,50,'FPDU') )
l= getDataSet('https://rbsp-ect.newmexicoconsortium.org/data_pub/rbspa/rept/level3/pitchangle/$Y/rbspa_rel03_ect-rept-sci-L3_$Y$m$d_v$(v,sep).cdf?L', tr, monitor.getSubtaskMonitor(50,70,'L Shells') )
l= synchronize( fdpu,l ) 
 
fdpu= collapse1( fdpu )  # collapse all pitch angles 
fdpu= fdpu[:,4]         # slice at one energy
 
lgrid= linspace( 1, 7, 40 )
 
monitor.setTaskProgress(80)
 
from org.virbo.dsutil import LSpec
lspec= LSpec.rebin( l, fdpu, lgrid, 1 )
 
ttag= lspec.property( QDataSet.DEPEND_0 )
ttag= collapse1(ttag) #  collapse1 takes the average of the min and max time tags.
 
lspec= link( ttag, lspec.property( QDataSet.DEPEND_1 ), lspec )
 
sliceAtL= lspec[:,10]
plot(lspec,renderType='nnSpectrogram')
plot(1,sliceAtL)

~~~~~

[Second Page](Second-Cookbook-Page)

