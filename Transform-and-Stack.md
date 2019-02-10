_The material on this page is current notes while @oceandlr is working through this._

To facilitate computations, including storage of intermediate results, the _Stack_ class enables manipulations of _DataSets_ as a stack. The _Transform_ class has a Stack and enables operations on that stack.

    class Transform(object):
    def __init__(self, dataSrc, dataSink, limit=1024):
        self.source = dataSrc
        self.sink = dataSink
        self.stack = Stack()
        self.window = limit
        self.keep = 0
        self.ops = {
            "+"    : self.add,
            "-"    : self.subtract,
            "*"    : self.multiply,
            "/"    : self.divide,
            '--'   : self.diff,
            'grad' : self.gradient,
            'hist' : self.histogram,
            'min' : self.min,
            'max' : self.max,
            'mean' : self.mean,
            'std'  : self.std
        }
        ...

The _Transform_ can initially populated from a _DataSource_, which therefore eases the model of reading in raw data from an existing database, using it as the basis for some derived data (e.g., rates, thresholds), and saving the derived data. Items can also be pushed onto the Stack from externally. This is illustrated below:

In python, you can store your setup material in a file and load it:
    > cat loads.py
    from sosdb import Sos
    from numsos.DataSource import SosDataSource
    from numsos.DataSink import SosDataSink
    from numsos.Transform import Transform
    from numsos.Stack import Stack
    
    src = SosDataSource()
    src.config(path='/dir/my-container')
    src.show_schemas()
    src.show_schema('meminfo_E5-2698')
    src.select(['timestamp','component_id','Active'],from_ = ['meminfo_E5-2698'],order_by = 'comp_time')
    dst1 = src.get_results()

    then:
    > python
    In [1]: %run loads.py


You can push the current DataSet to the Stack in a Transform:
 
    # Here we create a Transform, which is _not_ associated with a DataSource or DataSink:
    In [9]: t = Transform(None, None)

    # There is nothing on the Stack
    In [10]: t.show()

    # Push the current DataSet to the Stack:
    In [11]: t.push(dst1)
    Out[11]: <sosdb.DataSet.DataSet at 0x7f22dc97e450>

    In [12]: t.show()
    [TOP] 1000  ['timestamp', 'component_id', 'Active']


To get delta values for Active, you need to subtract values of Active, grouped by component_id and in timestamp order. You can do this by the following:

    # The operation will operate on the DataSet at the top of the Stack.
    # _keep_ is a list of columns from the original DataSet which will be retained in the result. 
    # This is a feature of operations in the _Transform_ class, which would not be available in 
    # numpy or basic _DataSet_ operations
    In [15]: t.diff(['Active'], group_name="component_id",keep=['timestamp'])
    Out[15]: <sosdb.DataSet.DataSet at 0x7f22d6c29fd0>

    In [16]: t.show()
    [TOP]  900  ['component_id', 'timestamp', 'Active_diff']

    In [21]: t.top().show(limit=3)
    component_id        timestamp      Active_diff 
    ---------------- ---------------- ---------------- 
            12.0 2018-02-16T17:59:13.003055              0.0 
            12.0 2018-02-16T17:59:14.002904              0.0 
            12.0 2018-02-16T17:59:15.002760              0.0 
    ---------------- ---------------- ---------------- 
    3 results

    
This leverages that fact that the _select_ statement, was ordered by 'comp_time', which means the results are time ordered for each component. 

If you had passed a _DataSource_ as a parameter, you can load its data onto the Stack: 

    In [24]: t_src = Transform(src,None)

    In [25]: t_src.show()

    In [26]: t_src.begin()
    Out[26]: <sosdb.DataSet.DataSet at 0x7f22d6bfbe10>

    In [27]: t_src.show()
    [TOP] 1000  ['timestamp', 'component_id', 'Active']
