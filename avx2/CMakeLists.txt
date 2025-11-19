enable_language(ASM)

set(KYBER_AVX2_SOURCES
    kem.c
    indcpa.c
    polyvec.c
    poly.c
    fq.S
    shuffle.S
    ntt.S
    invntt.S
    basemul.S
    consts.c
    rejsample.c
    cbd.c
    verify.c)

set(KYBER_AVX2_WARNING_FLAGS
    -Wall -Wextra -Wpedantic -Wmissing-prototypes -Wredundant-decls
    -Wshadow -Wpointer-arith -mavx2 -mbmi2 -mpopcnt
    -march=native -mtune=native -O3 -fomit-frame-pointer)
set(KYBER_AVX2_LINK_FLAGS "-Wl,-z,noexecstack")

function(kyber_avx2_apply_common_settings target)
  target_compile_features(${target} PRIVATE c_std_99)
  target_compile_options(${target} PRIVATE ${KYBER_AVX2_WARNING_FLAGS})
  target_link_options(${target} PRIVATE ${KYBER_AVX2_LINK_FLAGS})
endfunction()

if(NOT TARGET pqcrystals_fips202_ref)
  add_library(pqcrystals_fips202_ref SHARED fips202.c)
  target_include_directories(pqcrystals_fips202_ref PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
  kyber_avx2_apply_common_settings(pqcrystals_fips202_ref)
endif()

add_library(pqcrystals_fips202x4_avx2 SHARED
            fips202x4.c
            keccak4x/KeccakP-1600-times4-SIMD256.c)
target_include_directories(pqcrystals_fips202x4_avx2 PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/keccak4x)
kyber_avx2_apply_common_settings(pqcrystals_fips202x4_avx2)

function(kyber_avx2_add_variant alg k)
  set(lib_name pqcrystals_kyber${alg}_avx2)
  add_library(${lib_name} SHARED
              ${KYBER_AVX2_SOURCES}
              symmetric-shake.c
              fips202.c
              fips202x4.c
              keccak4x/KeccakP-1600-times4-SIMD256.c)
  target_include_directories(${lib_name} PUBLIC
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/keccak4x)
  target_compile_definitions(${lib_name} PRIVATE KYBER_K=${k})
  kyber_avx2_apply_common_settings(${lib_name})

  if(BUILD_TESTING)
    kyber_avx2_add_tests(${alg} ${k} ${lib_name})
  endif()
endfunction()

function(kyber_avx2_add_tests alg k lib_target)
  set(test_include_dirs
      ${CMAKE_CURRENT_SOURCE_DIR}
      ${CMAKE_CURRENT_SOURCE_DIR}/test
      ${CMAKE_CURRENT_SOURCE_DIR}/keccak4x)

  set(test_kyber_target test_kyber${alg}_avx2)
  add_executable(${test_kyber_target}
                 test/test_kyber.c
                 randombytes.c)
  target_include_directories(${test_kyber_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_kyber_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_kyber_target} PRIVATE ${lib_target})
  kyber_avx2_apply_common_settings(${test_kyber_target})
  add_test(NAME avx2.test_kyber${alg} COMMAND ${test_kyber_target})

  set(test_vectors_target test_vectors${alg}_avx2)
  add_executable(${test_vectors_target}
                 test/test_vectors.c)
  target_include_directories(${test_vectors_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_vectors_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_vectors_target} PRIVATE ${lib_target})
  kyber_avx2_apply_common_settings(${test_vectors_target})
  add_test(NAME avx2.test_vectors${alg} COMMAND ${test_vectors_target})

  set(test_speed_target test_speed${alg}_avx2)
  add_executable(${test_speed_target}
                 test/test_speed.c
                 test/cpucycles.c
                 test/speed_print.c
                 randombytes.c)
  target_include_directories(${test_speed_target} PRIVATE ${test_include_dirs})
  target_compile_definitions(${test_speed_target} PRIVATE KYBER_K=${k})
  target_link_libraries(${test_speed_target} PRIVATE ${lib_target})
  kyber_avx2_apply_common_settings(${test_speed_target})
endfunction()

kyber_avx2_add_variant(512 2)
kyber_avx2_add_variant(768 3)
kyber_avx2_add_variant(1024 4)
