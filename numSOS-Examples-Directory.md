Here we discuss some examples in numSOS under bin.

First, though, some related/support functions are under numsos:
## Support functions
### ArgParse
Supports getting command line arguments, including parsing time arguments. Some predefined arguments are in the code as follows:

    class ArgParse(object):
    def __init__(self, description):
        self.parser = argparse.ArgumentParser(description=description)
        self.parser.add_argument(
            "--path", required=True,
            help="The path to the database.")
        self.parser.add_argument(
            "--create", action="store_true",
            help="Create a new SOS database. " \
            "The --path parameter specifies the path to the new " \
            "database.")
        self.parser.add_argument(
            "--mode", metavar="FILE-CREATION-MASK", type=int,
            help="The permissions to assign to SOS database files.")
        self.parser.add_argument(
            "--verbose", action="store_true",
            help="Request verbose query output")
        self.parser.add_argument(
            "--monthly", action="store_true",
            help="Show results in the last 30 days")
        self.parser.add_argument(
            "--weekly", action="store_true",
            help="Show results in the last 7 days")
        self.parser.add_argument(
            "--daily", action="store_true",
            help="Show results in the last 24 hours")
        self.parser.add_argument(
            "--today", action="store_true",
            help="Show today's results (since midnight)")
        self.parser.add_argument(
            "--hourly", action="store_true",
            help="Show results in the last hour")
        self.parser.add_argument(
            "--begin",
            type=valid_date,
            help="Specify the start time/date for similar jobs. " \
            "Format is [CC]YY/MM/DD HH:MM or [CC]YY-MM-DD HH:MM")
        self.parser.add_argument(
            "--end",
            type=valid_date,
            help="Specify the end time/date for similar jobs. ")
        self.parser.add_argument(
            "--period",
            type=period_spec,
            help="Specify a period for the analysis." \
            "The format is [count][units] where," \
            "  count : A number\n" \
            "  units :\n" \
            "        s - seconds\n" \
            "        m - minutes\n" \
            "        h - hours\n" \
            "        d - days\n")
    
     ...


## Examples
### memused

Main uses ArgParse to get the required arguments, which are _path_, _schema_ (if not default value), and optionally times.

    if __name__ == "__main__":
      parser = ArgParse(description="Compute memory summary statistics for a job")
      parser.add_argument(
          "--schema", required=False, default='meminfo',
          help="The meminfo schema name.")
      args = parser.parse_args()
      (start, end) = get_times_from_args(args)
      where = []
      if start > 0:
          where.append([ 'timestamp', Sos.COND_GE, start ])
      if end > 0:
          where.append([ 'timestamp', Sos.COND_LE, end ])


MemUsed uses the path to create a SOS container, which is used to create a SoSDataSource()
      
      cont = Sos.Container(args.path)
      src = SosDataSource()
      src.config(cont=cont)
      src.select([ 'timestamp', 'job_id', 'component_id', 'MemTotal', 'MemFree' ],
                 from_    = [ args.schema ],
                 where    = where,
                 order_by = 'timestamp')


One could test these commands in ipython. NOTE: the '/' at the end of the value for the path is necessary:
    
    In [20]: cont = Sos.Container('/XXX/')
    
    In [21]: src = SosDataSource()
    
    In [22]: src.config(cont=cont)
    
    In [23]: src.select(['timestamp','component_id','Active','MemFree'],from_ = ['meminfo_E5-2698'], order_by = 'comp_time')
     
    In [24]: src.show()
    meminfo_E5-2698                                                 
    timestamp       component_id    Active          MemFree         
    --------------- --------------- --------------- --------------- 
    (1518803953, 3055)              12           82672       129869024 
    (1518803954, 2905)              12           82672       129864932 
    ...


MemUsed then creates a class, Xfrm, which inherits from Transform, and reads in the values:

    xfrm = Xfrm(src, None, limit=1024 * 1024)  
    # class Xfrm(Transform)                                                
    res = xfrm.begin()                                                                         
    while res:                                                                                 
        res = xfrm.next()                                                                      
        if res is not None:                                                                    
            # concatenate TOP and TOP~1                                                        
            xfrm.concat()                                                                      
                                        


MemUsed also assumes the SOS database has a schema called 'job info' with job info:

     class Xfrm(Transform):
      def get_job_info(self, job_id):
          src = SosDataSource()
          src.config(cont=self.source.cont)
          src.select([ 'job_id', 'job_name', 'job_user' ],
                     from_    = [ 'jobinfo' ],
                     where    = [ [ 'job_id', Sos.COND_EQ, job_id ] ],
                     order_by = 'job_id')
          res = src.get_results(limit=1)
          return res.array('job_name')[0], res.array('job_user')[0]





    #!/usr/bin/env python
    from __future__ import print_function
    from sosdb import Sos
    from numsos.DataSource import SosDataSource
    from numsos.DataSink import CsvDataSink, SosDataSink
    from numsos.Transform import Transform
    from sosdb import DataSet
    from numsos.ArgParse import ArgParse
    import numpy as np
    import datetime as dt
    import time
    import argparse
    import sys
    
    def get_times_from_args(args):
      if args.begin:
          start = int(args.begin.strftime("%s"))
      else:
          start = 0
      if args.end:
          end = int(args.end.strftime("%s"))
      else:
          end = 0
      if args.period:
          end = time.time()
          start = end - args.period
      return (start, end)
    
    class Xfrm(Transform):
      def get_job_info(self, job_id):
          src = SosDataSource()
          src.config(cont=self.source.cont)
          src.select([ 'job_id', 'job_name', 'job_user' ],
                     from_    = [ 'jobinfo' ],
                     where    = [ [ 'job_id', Sos.COND_EQ, job_id ] ],
                     order_by = 'job_id')
          res = src.get_results(limit=1)
          return res.array('job_name')[0], res.array('job_user')[0]
    
      def mem_stats(self, values):
          self.dup()
          self.mean([ 'MemFree' ], group_name='component_id')
          job_size = self.pop().get_series_size()
    
          data = self.top()
  
          # Compute (MemTotal - MemFree) / MemTotal
          memUsedRatio = (data['MemTotal'] - data['MemFree']) / data['MemTotal']
          memUsedRatio *= 100.0
          memUsedRatio.rename(0, 'Mem_Used_Pct')
    
          # compute the standard deviation
          self.push(memUsedRatio)
          self.std([ 'Mem_Used_Pct' ])
          result = self.pop()
    
          # compute the mean
          self.push(memUsedRatio)
          self.mean([ 'Mem_Used_Pct' ])
          result <<= self.pop()
    
          # compute the min memory used
          memUsedRatio <<= data['component_id']
          self.push(memUsedRatio)
          self.min([ 'Mem_Used_Pct' ], group_name='component_id')
          self.minrow('Mem_Used_Pct_min')
          self.top().rename('component_id', 'Min_Mem_Nid')
          result <<= self.pop()
    
          # compute the max memory used
          self.push(memUsedRatio)
          self.max([ 'Mem_Used_Pct' ], group_name='component_id')
          self.maxrow('Mem_Used_Pct_max')
          self.top().rename('component_id', 'Max_Mem_Nid')
          result <<= self.pop()
    
          job_id = int(values[0])
          job_name, job_user = self.get_job_info(job_id)
    
          print("{0:12} {1:12} {2:12} {3:12} "
                "{4:12} {5:12.2f} {6:12} {7:12.8f} {8:12.8f} {9:12.8f} ".format(
                    int(values[0]),
                    job_name, job_user,
                    job_size,
                    int(result.array('Min_Mem_Nid')[0]),
                    result.array('Mem_Used_Pct_min')[0],
                    int(result.array('Max_Mem_Nid')[0]),
                    result.array('Mem_Used_Pct_max')[0],
                    result.array('Mem_Used_Pct_mean')[0],
                    result.array('Mem_Used_Pct_std')[0]))
    
    if __name__ == "__main__":
      parser = ArgParse(description="Compute memory summary statistics for a job")
      parser.add_argument(
          "--schema", required=False, default='meminfo',
          help="The meminfo schema name.")
      args = parser.parse_args()
      (start, end) = get_times_from_args(args)
      where = []
      if start > 0:
          where.append([ 'timestamp', Sos.COND_GE, start ])
      if end > 0:
          where.append([ 'timestamp', Sos.COND_LE, end ])
    
      cont = Sos.Container(args.path)
      src = SosDataSource()
      src.config(cont=cont)
      src.select([ 'timestamp', 'job_id', 'component_id', 'MemTotal', 'MemFree' ],
                 from_    = [ args.schema ],
                 where    = where,
                 order_by = 'timestamp')
      print("{0:12} {1:12} {2:12} {3:12} {4:12} {5:12} {6:12} {7:12} {8:12} {9:12}".format(
          "Job ID", "Job Name", "User",
          "Job Size",
          "Min Used NID", "Min Used %",
          "Max Used NID", "Max Used %",
          "Mean %", "Std"))
      print("{0:12} {1:12} {2:12} {3:12} {4:12} {5:12} {6:12} {7:12} {8:12} {9:12}".format(
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-")))
    
      xfrm = Xfrm(src, None, limit=1024 * 1024)
      res = xfrm.begin()
      while res:
          res = xfrm.next()
          if res is not None:
              # concatenate TOP and TOP~1
              xfrm.concat()
    
      xfrm.for_each([ 'job_id' ], xfrm.mem_stats)
    
      print("{0:12} {1:12} {2:12} {3:12} {4:12} {5:12} {6:12} {7:12} {8:12} {9:12}".format(
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-"),
          "-".ljust(12, "-")))