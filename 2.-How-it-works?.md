# 1. Introduction
Briefly, Data Warehousing(DW) is an colection of tecnologies for support decision. In this case, based on code metrics.To more informations, see [link](http://docs.oracle.com/cd/B10500_01/server.920/a96520/concept.htm#50413)

![Figure 1. Architecture of DW](http://i62.tinypic.com/2elb3pw.png)

# 2.  Tools
The figure above show by step how DW is runned. In list below, it's possible see explanation about any tool:

## 2.1 Pentaho Plataform
This is responsible to manage view, search of OLAP data and make transformations, through of Pentaho BI-server and Pentaho Data Integration. They are open source tools, and repository can be found in [here](https://github.com/pentaho/pentaho-platform).

## 2.2 Data Warehouse
In this case is used Mysql, but this can be changed easily

## 2.3 Font of data
All metrics are extracted by analizo, see your page in [link](https://github.com/analizo/analizo).

### 2.3.1 About metrics
To see all metrics supported, uses ```analizo metrics -l ```