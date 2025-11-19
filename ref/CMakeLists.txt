set(KYBER_REF_SOURCES
    kem.c
    indcpa.c
    polyvec.c
    poly.c
    ntt.c
    cbd.c
    reduce.c
    verify.c)

set(KYBER_REF_WARNING_FLAGS
    -Wall -Wextra -Wpedantic -Wmissing-prototypes -Wredundant-decls
    -Wshadow -Wpointer-arith -O3 -fomit-frame-pointer)
set(KYBER_REF_LINK_FLAGS "-Wl,-z,noexecstack")

function(kyber_ref_apply_common_settings target)
  target_compile_features(${target} PRIVATE c_std_99)
  target_compile_options(${target} PRIVATE ${KYBER_REF_WARNING_FLAGS})
  target_link_options(${target} PRIVATE ${KYBER_REF_LINK_FLAGS})
endfunction()

if(KYBER_BUILD_NIST_KAT)
  find_package(OpenSSL REQUIRED COMPONENTS Crypto)
endif()

add_library(pqcrystals_fips202_ref SHARED fips202.c)
kyber_ref_apply_common_settings(pqcrystals_fips202_ref)
target_include_directories(pqcrystals_fips202_ref PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

function(kyber_ref_add_variant alg k)
  set(lib_name pqcrystals_kyber${alg}_ref)
  add_library(${lib_name} SHARED ${KYBER_REF_SOURCES} symmetric-shake.c)
  target_include_directories(${lib_name} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
  target_compile_definitions(${lib_name} PRIVATE KYBER_K=${k})
  target_link_libraries(${lib_name} PRIVATE pqcrystals_fips202_ref)
  kyber_ref_apply_common_settings(${lib_name})

  if(BUILD_TESTING)
    kyber_ref_add_tests(${alg} ${k} ${lib_name})
  endif()

  if(KYBER_BUILD_NIST_KAT)
    kyber_ref_add_nistkat(${alg} ${k} ${lib_name})
  endif()
endfunction()

function(kyber_ref_add_tests alg k lib_target)
  set(test_include_dirs
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test)

  set(test_kyber_target test_kyber${alg}_ref)
  add_executable(${test_kyber_target}
                 test/test_kyber.c
                 randombytes.c)
  target_include_directories(${test_kyber_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_kyber_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_kyber_target} PRIVATE ${lib_target} pqcrystals_fips202_ref)
  kyber_ref_apply_common_settings(${test_kyber_target})
  add_test(NAME ref.test_kyber${alg} COMMAND ${test_kyber_target})

  set(test_vectors_target test_vectors${alg}_ref)
  add_executable(${test_vectors_target}
                 test/test_vectors.c)
  target_include_directories(${test_vectors_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_vectors_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_vectors_target} PRIVATE ${lib_target} pqcrystals_fips202_ref)
  kyber_ref_apply_common_settings(${test_vectors_target})
  add_test(NAME ref.test_vectors${alg} COMMAND ${test_vectors_target})

  set(test_speed_target test_speed${alg}_ref)
  add_executable(${test_speed_target}
                 test/test_speed.c
                 test/cpucycles.c
                 test/speed_print.c
                 randombytes.c)
  target_include_directories(${test_speed_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_speed_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_speed_target} PRIVATE ${lib_target} pqcrystals_fips202_ref)
  kyber_ref_apply_common_settings(${test_speed_target})
endfunction()

function(kyber_ref_add_nistkat alg k lib_target)
  if(NOT KYBER_BUILD_NIST_KAT)
    return()
  endif()
  set(nist_target PQCgenKAT_kem${alg}_ref)
  add_executable(${nist_target}
                 nistkat/PQCgenKAT_kem.c
                 nistkat/rng.c)
  target_include_directories(${nist_target} PRIVATE
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/nistkat)
  target_compile_definitions(${nist_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${nist_target} PRIVATE ${lib_target} OpenSSL::Crypto)
  kyber_ref_apply_common_settings(${nist_target})
endfunction()

kyber_ref_add_variant(512 2)
kyber_ref_add_variant(768 3)
kyber_ref_add_variant(1024 4)
