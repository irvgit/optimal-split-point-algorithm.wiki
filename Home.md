# optimal split point algorithm
Welcome to the optimal-split-point-algorithm wiki!

# About:
Determines the optimal split point of a range.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny
- Entirely constexpr
- Versatile (works generically with ranges)
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)
- Free from any warnings (even with all -Wflags set).

# Example
```cpp
auto optimally_split_dynamic_deflate_block     = osp::optimal_binary_split(lz77_tokens, calculate_dynamic_block_size);       // subrange pair
auto optimal_dynamic_deflate_block_split_point = osp::optimal_binary_split_point(lz77_tokens, calculate_dynamic_block_size); // split point iterator
```

# Documentation
## osp::efficient_binary_split_point
###### Defined in header "optimal_split_point.hpp"

### Call Signature
(1)
```cpp
    template <
        std::input_iterator                    tp_input_iterator_t,
        std::sentinel_for<tp_input_iterator_t> tp_sentinel_iterator_t,
        typename                               tp_cost_operation_t,
        typename                               tp_comp_operation_t  = std::less<>,
        typename                               tp_cost_projection_t = std::identity,
        typename                               tp_comp_projection_t = std::identity
    >
    requires (
        std::predicate<
            tp_comp_operation_t,
            std::invoke_result_t<
                std::plus<>,
                std::invoke_result_t<
                    tp_cost_operation_t,
                    std::invoke_result_t<
                        tp_cost_projection_t,
                        std::ranges::subrange<
                            tp_input_iterator_t,
                            tp_input_iterator_t
                        >
                    >
                >,
                std::invoke_result_t<
                    tp_cost_operation_t,
                    std::invoke_result_t<
                        tp_cost_projection_t,
                        std::ranges::subrange<
                            tp_input_iterator_t,
                            tp_sentinel_iterator_t
                        >
                    >
                >
            >,
            std::invoke_result_t<
                tp_cost_operation_t,
                std::invoke_result_t<
                    tp_cost_projection_t,
                    std::ranges::subrange<
                        tp_input_iterator_t,
                        tp_sentinel_iterator_t
                    >
                >
            >
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_iterator_t    p_first,
        tp_sentinel_iterator_t p_last,
        tp_cost_operation_t    p_cost_operation,
        tp_comp_operation_t    p_comp_operation  = {},
        tp_cost_projection_t   p_cost_projection = {},
        tp_comp_projection_t   p_comp_projection = {}
    )
    const
    -> tp_input_iterator_t;
```
(2)
```cpp
    template <
        std::ranges::input_range tp_input_range_t,
        typename                 tp_cost_operation_t,
        typename                 tp_comp_operation_t  = std::less<>,
        typename                 tp_cost_projection_t = std::identity,
        typename                 tp_comp_projection_t = std::identity
    >
    requires (
        std::predicate<
            tp_comp_operation_t,
            std::invoke_result_t<
                std::plus<>,
                std::invoke_result_t<
                    tp_cost_operation_t,
                    std::invoke_result_t<
                        tp_cost_projection_t,
                        std::ranges::subrange<
                            std::ranges::iterator_t<tp_input_range_t>,
                            std::ranges::iterator_t<tp_input_range_t>
                        >
                    >
                >,
                std::invoke_result_t<
                    tp_cost_operation_t,
                    std::invoke_result_t<
                        tp_cost_projection_t,
                        std::ranges::subrange<
                            std::ranges::iterator_t<tp_input_range_t>,
                            std::ranges::sentinel_t<tp_input_range_t>
                        >
                    >
                >
            >,
            std::invoke_result_t<
                tp_cost_operation_t,
                std::invoke_result_t<
                    tp_cost_projection_t,
                    std::ranges::subrange<
                        std::ranges::iterator_t<tp_input_range_t>,
                        std::ranges::sentinel_t<tp_input_range_t>
                    >
                >
            >
        >
    )
    auto constexpr operator()[[nodiscard]] (
        tp_input_range_t&&   p_range,
        tp_cost_operation_t  p_cost_operation,
        tp_comp_operation_t  p_comp_operation  = {},
        tp_cost_projection_t p_cost_projection = {},
        tp_comp_projection_t p_comp_projection = {}
    )
    const
    -> std::ranges::iterator_t<tp_input_range_t>;
```
### Parameters
1)   **p_first, p_last**      - the iterator-sentinel pair defining the range

2)   **p_range**              - the range of elements to examine

1,2) **tp_cost_operation_t**  - unary operation callable object that yields the subrange cost when invoked with any of the following subranges `{first, last}`, `{first, it}`, `{it, last}`

1,2) **tp_comp_operation_t**  - binary predicate callable object that yields `true` if `a`(*current subrange cost*) is better than `b`(*best cost so far*), otherwise `false`.

1,2) **tp_cost_projection_t** - projection to apply to the subrange before invoking `p_cost_operation`

1,2) **tp_comp_projection_t** - projection to apply to the invocation result of `p_cost_operation` before invoking `p_comp_operation`

### Return value
1,2) Iterator to the split point, containing one of the following values:
- **success**: `it` denoting the end of the first partition and the start of the second partition
- **failure**: `last` denoting no best split was found

### Template parameters:
1,2) **tp_downscaling**          - extra stride in which to step by

1,2) **tp_disable_backtracking** - (optional) flag to disable backtracking the last `tp_downscaling` stride step to the most efficient point
    
### Notes:
- Increasing `tp_downscaling` will increase performance however will decrease efficiency.


- `tp_disable_backtracking` is redundant if the condition `(!tp_disable_backtracking && tp_downscaling && std::bidirectional_iterator<tp_input_iterator_t>)` is true

- If `tp_downscaling` is zero, the use of `optimal_binary_split_point` would be more elegant.
