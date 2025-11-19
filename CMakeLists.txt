cmake_minimum_required(VERSION 3.16)
project(kyber C)

option(KYBER_BUILD_REF "Build the reference implementation" ON)
option(KYBER_BUILD_AVX2 "Build the AVX2 implementation" OFF)
option(KYBER_BUILD_NIST_KAT "Build the NIST known-answer-test binaries" OFF)

include(CTest)

if(KYBER_BUILD_REF)
  add_subdirectory(ref)
endif()

if(KYBER_BUILD_AVX2)
  add_subdirectory(avx2)
endif()
