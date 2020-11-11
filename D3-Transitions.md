I wanted to add a transition to the lollipops so that they don't randomly reappear in another spot.
I knew of the function .transition() so I tried adding that to the lollipops the same way as I did with the lollistick.
```jsx
 // Update lollipop
      target.selectAll('.lollipop')
        .data(getPlaces(data, currentType))
        .join('circle')**.transition().duration(500)**
          .attr('cx', d => x(d[currentColumn]))
          .attr('cy', d => y(d.location) + 4.5)
           .on("mouseover", (event, d) => {
              select('.tooltip').transition()
              .duration(200)
              .style("opacity", .9);

              select('.tooltip').html(`${d[currentColumn]} ${currentColumn === 'capacity' ? 'parking spots' : 
                'charging points'} `)
              .style('left', `${event.pageX}px`)
              .style('top', `${event.pageY - 28}px`);
            });
```