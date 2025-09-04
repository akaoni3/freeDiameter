# The dict_cxdx extension
PROJECT("Diameter CxDx (IMS Cx/Dx applications) dictionary definitions" C)

# Compile as a module
FD_ADD_EXTENSION(dict_cxdx dict_cxdx.c)

####
## INSTALL section ##
INSTALL(TARGETS dict_cxdx
        LIBRARY DESTINATION ${INSTALL_EXTENSIONS_SUFFIX}
        COMPONENT freeDiameter-dictionary-cxdx)
