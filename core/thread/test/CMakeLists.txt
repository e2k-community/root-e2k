# Copyright (C) 1995-2019, Rene Brun and Fons Rademakers.
# All rights reserved.
#
# For the licensing terms see $ROOTSYS/LICENSE.
# For the list of contributors see $ROOTSYS/README/CREDITS.

ROOT_ADD_GTEST(testRWLock testRWLock.cxx LIBRARIES Core Thread Hist)
if(imt)
  target_link_libraries(testRWLock PRIVATE TBB::tbb)
endif()

ROOT_ADD_GTEST(testTThreadedObject testTThreadedObject.cxx LIBRARIES Hist)

if(CMAKE_SYSTEM_PROCESSOR MATCHES "^e2k")
  # One pass takes ~30 s on e2k (cling's JIT through lccrt), 50 passes exceed the test timeout.
  ROOT_ADD_GTEST(testInterpreterLock testInterpreterLock.cxx LIBRARIES Imt REPEATS 10)
elseif(NOT MSVC OR CMAKE_SIZEOF_VOID_P EQUAL 8)
  ROOT_ADD_GTEST(testInterpreterLock testInterpreterLock.cxx LIBRARIES Imt REPEATS 50)
else()
  ROOT_ADD_GTEST(testInterpreterLock testInterpreterLock.cxx LIBRARIES Imt REPEATS 40)
endif()
