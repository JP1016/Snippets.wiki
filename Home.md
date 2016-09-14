import os, os.path
list_of_paths=[]
def SubDirPath (d):
    return filter(os.path.isdir, [os.path.join(d,f) for f in os.listdir(d)])
for i in SubDirPath(r"C:\TestDir"):
    list_of_paths.append(i)

for paths in list_of_paths:
    complete_path=paths+"\__init__.py"
    with open(complete_path,'w'):
        pass
