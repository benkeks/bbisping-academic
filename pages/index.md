---
layout: start
title: Benjamin Bisping's Research
permalink: /
weight: 1
---

{% assign width = 1140 %}
{% assign height = 4000 %}
{% assign cap_at_year = 2019 %}

{% assign products = site.data.products | sort: "date" | reverse %}
{% assign positions = site.data.positions | sort: "start" %}

{% assign product_years = products | group_by_exp: "prod", "prod.date | truncate: 4, ''" %}

{% for ar in site.data.areas %}
<div class="area-info" id="area-{{ar.id}}" data-id="{{ar.id}}">
  <h2 class="area-name" style="border-bottom: 3px solid {{ar.color}}">{{ar.name}}</h2>
  <p class="area-description">{{ar.description | markdownify}}</p>
</div>
{% endfor %}

<div id="product-canvas" class="justify-content-center" style="width: {{width}}px; position: relative;">

{% for position in positions %}
<div
  id="position-{{ position.id }}"
  class="cv-position"
  data-id="{{ position.id }}"
  data-start="{{ position.start }}"
  data-end="{{ position.end }}"
  data-index="{{ forloop.index0 }}"
  tabindex="0"
  role="button"
  aria-expanded="false">
  <div class="cv-position-handle">{{ position.short_title | default: position.organization | default: position.title }}</div>
  <div class="cv-position-card">
    {% if position.organization %}
    <div class="cv-position-organization">
      {% if position.organization_url %}
      <a href="{{ position.organization_url }}">{{ position.organization }}</a>
      {% else %}
      {{ position.organization }}
      {% endif %}
    </div>
    {% endif %}
    <div class="cv-position-title-row">
      {% if position.url %}
      <a href="{{ position.url }}" class="cv-position-title">{{ position.title }}</a>
      {% else %}
      <span class="cv-position-title">{{ position.title }}</span>
      {% endif %}
    </div>
    <div class="cv-position-date-range">
      {{ position.start | date: "%Y-%m" }} – {% if position.end %}{{ position.end | date: "%Y-%m" }}{% else %}present{% endif %}
    </div>
    {% if position.location %}
    <div class="cv-position-location">{{ position.location }}</div>
    {% endif %}
    {% if position.description %}
    <div class="cv-position-description">{{ position.description | markdownify }}</div>
    {% endif %}
  </div>
</div>
{% endfor %}

<svg width="{{width}}" height="0" id="research-history">
  <defs>
  </defs>
</svg>

{% for y in product_years %}
<div class="year-mark" data-year="{{y.name}}">{{y.name}}</div>
{% endfor %}


{% for y in product_years %}
  {% assign products_by_area = y.items | group_by: "area" %}
  {% for a in site.data.areas %}
    {% assign prods = products_by_area | find: 'name', a.id %}
    {% for p in prods.items %}
      {% include elements/product.html product=p num=forloop.index0 %}
    {% endfor %}
  {% endfor %}
{% endfor %}

<button type="button" id="show-times" class="btn btn-light">Show student times</button>
</div>

<div style="text-align: center;">
  <a href="/cv" title="If you look for a printable (boring) version of my curriculum vitae">Tabular CV</a>
</div>

<script type="module">

const width = {{width}};
const height = {{height}};
const initialCapYear = {{cap_at_year}};
let capAtYear = initialCapYear;

function parseYearMonth(value, endOfPeriod = false) {
  if (!value) return null;
  const [yearString, monthString] = value.split('-');
  const year = parseInt(yearString, 10);
  const month = monthString ? parseInt(monthString, 10) : (endOfPeriod ? 12 : 1);
  return endOfPeriod ? new Date(year, month, 0) : new Date(year, month - 1, 1);
}

// Shared click/focus/keyboard wiring for focusable page elements.
function bindFocusNavigation(selection, getKey, ignoreLinks = false) {
  selection
    .on("click", function (e, d) {
      if (ignoreLinks && e.target.closest('a')) return;
      navigateFocus(getKey.call(this, d), "click");
    })
    .on("focus", function (e, d) {
      if (ignoreLinks && e.target.closest('a')) return;
      navigateFocus(getKey.call(this, d), "focus");
    })
    .on("keydown", function (e, d) {
      if (e.key !== "Enter" && e.key !== " ") return;
      e.preventDefault();
      navigateFocus(getKey.call(this, d), "keyboard");
    });
}

// Links from `links: { <kind>: [ids] }` in products.yml, pointing from the referenced product to the declaring one.
const productLinks = [
{%- for p in site.data.products %}{% for group in p.links %}{% for from in group[1] %}
  { kind: {{ group[0] | jsonify }}, from: {{ from | jsonify }}, to: {{ p.id | jsonify }} },
{%- endfor %}{% endfor %}{% endfor %}
];

const areas = {{site.data.areas | jsonify }};
const areaNums = new Map(areas.map((a, i) => [a.id, i]));
const areaNames = areas.map(a => a.id);

const areaInfos = d3.selectAll(".area-info")
  .datum(function() { return this.dataset; });

const positions = d3.selectAll(".cv-position")
  .datum(function() { return {
    id: this.dataset.id,
    start: parseYearMonth(this.dataset.start),
    end: parseYearMonth(this.dataset.end, true),
    index: parseInt(this.dataset.index, 10)
  }; });
bindFocusNavigation(positions, function () { return this.id; }, true);

const positionsData = positions.data();
const positionHandleSpread = positionsData.length > 0 ? Math.min(280, 84 + positionsData.length * 34) : 0;

const products = d3.selectAll("div.product")
  .datum(function() { return {
    id: this.id.slice("product-".length),
    date: new Date(this.dataset.date),
    year: parseInt(this.dataset.year, 10),
    area: this.dataset.area,
    num: parseInt(this.dataset.num, 10)
  }; });
bindFocusNavigation(products, function () { return this.id; });
products.selectAll("*")
  .on("focus", function () { navigateFocus(this.closest('.product').id, "focus"); });

const productsData = products.data();

const bounds = d3.extent(productsData, d => d.year);
const years = d3.range(bounds[0], bounds[1] + 2);

const productsByYear = d3.group(productsData, d => d.year);

// One row per year: dampened product counts per area, feeding the stream graph.
const areaGraph = years.map(y => {
  const row = d3.rollup(productsByYear.get(y) || [], v => v.length, p => p.area);
  row.forEach((v, k) => row.set(k, .2 + v ** .8));
  row.year = y;
  return row;
});

let focus = '';
let expandedProduct = null;

const stacking = d3.stack()
  .keys(areaNames)
  .value((d, k) => {
    const val = d.get(k) || 0.2;
    return val * (k == focus ? 1.5 : 1.0);
  })
  .offset(d3.stackOffsetWiggle);

const x = d3.scaleLinear([-8.5,8.5], [0, width]);
const y = d3.scaleLinear([bounds[0], bounds[1] + .5], [height,0]);
const yD = d3.scaleTime([new Date(bounds[0],5,1), new Date(bounds[1],11,31)], [height,0]);
const graphEndDate = new Date(bounds[1],11,31);

const graphShapes = d3.area()
  .x0(d => x(d[0]))
  .x1(d => x(d[1]))
  .y(d => y(d.data.year))
  .curve(d3.curveCardinal);

const svg = d3.select("#research-history");

// Background patterns for the areas (color plus watermark symbols).
svg.select("defs").selectAll("pattern")
  .data(areas)
  .join("pattern")
  .attr("id", d => "pattern-" + d.id)
  .attr("x", 0)
  .attr("y", 0)
  .attr("width", 200)
  .attr("height", 200)
  .attr("patternUnits", "userSpaceOnUse")
  .html((d,i) =>
    `<rect x="0" y="0" width="200" height="200" fill="${d.color}"></rect>
      <text fill="white" class="pattern-watermark" x="50" y="${40 + (i * 20) % 50}" font-size="4rem">${d.symbols}</text>
      <text fill="white" class="pattern-watermark" x="150" y="${140 + (i * 20) % 50}" font-size="4rem">${d.symbols}</text>`
  )

let currentStack = stacking(areaGraph);

const path = svg.selectAll("path")
  .data(currentStack)
  .join("path")
    .attr("d", graphShapes)
    .classed("area", true)
    .attr("id", (d,i) => "area-" + areas[i].id)
    .attr("fill", (d,i) => `url(#pattern-${areas[i].id})`);
bindFocusNavigation(path, d => "area-" + d.key);

// Arrows between linked products, drawn above the areas (after them, so the area selection above is unaffected).
svg.select("defs").append("marker")
  .attr("id", "link-arrowhead")
  .attr("class", "link-arrowhead")
  .attr("viewBox", "0 0 10 10")
  .attr("refX", 9)
  .attr("refY", 5)
  .attr("markerWidth", 7)
  .attr("markerHeight", 7)
  .attr("markerUnits", "userSpaceOnUse")
  .attr("orient", "auto")
  .append("path")
    .attr("d", "M0,0 L10,5 L0,10 z");

const productsById = new Map(productsData.map(d => [d.id, d]));
const linksData = productLinks
  .map(l => ({ ...l, source: productsById.get(l.from), target: productsById.get(l.to) }))
  .filter(l => l.source && l.target);
const links = svg.append("g")
  .attr("class", "product-links")
  .selectAll("path")
  .data(linksData)
  .join("path")
    .attr("class", d => "product-link link-" + d.kind)
    .attr("marker-end", "url(#link-arrowhead)")
    .attr("d", linkShape);

const linksFrom = d3.group(linksData, l => l.source.id);
const linksTo = d3.group(linksData, l => l.target.id);

// Shortest link distances of all products transitively reachable from `start` along `adjacency`.
function reachable(start, adjacency, next) {
  const distances = new Map();
  let frontier = [start];
  for (let distance = 1; frontier.length > 0; distance++) {
    const nextFrontier = [];
    for (const id of frontier) {
      for (const l of adjacency.get(id) || []) {
        const nextId = next(l);
        if (nextId !== start && !distances.has(nextId)) {
          distances.set(nextId, distance);
          nextFrontier.push(nextId);
        }
      }
    }
    frontier = nextFrontier;
  }
  return distances;
}

let focussedProductId = null;
let hoveredProductId = null;

// Show links on the ancestor/descendant chains of the hovered (or else focussed) product,
// and, dimmed, the further links touching those chains (non-recursively).
// Links more than two steps away from the active product are marked as far (weaker).
function updateLinkHighlight() {
  const active = hoveredProductId || focussedProductId;
  if (!active) {
    links.classed("link-primary", false).classed("link-secondary", false).classed("link-far", false);
    products.classed("product-connected", false);
    return;
  }
  const ancestors = reachable(active, linksTo, l => l.source.id);
  const descendants = reachable(active, linksFrom, l => l.target.id);
  const inHierarchy = id => ancestors.has(id) || descendants.has(id);
  products.classed("product-connected", d => d.id !== active && inHierarchy(d.id));
  const isPrimary = l =>
    l.target.id === active || ancestors.has(l.target.id)
    || l.source.id === active || descendants.has(l.source.id);
  const productDistance = id => id === active ? 0
    : Math.min(ancestors.get(id) ?? Infinity, descendants.get(id) ?? Infinity);
  const linkDistance = l => Math.min(productDistance(l.source.id), productDistance(l.target.id)) + 1;
  links
    .classed("link-primary", isPrimary)
    .classed("link-secondary", l => !isPrimary(l) && (inHierarchy(l.source.id) || inHierarchy(l.target.id)))
    .classed("link-far", l => linkDistance(l) > 2);
}

products
  .on("mouseenter", (e, d) => { hoveredProductId = d.id; updateLinkHighlight(); })
  .on("mouseleave", () => { hoveredProductId = null; updateLinkHighlight(); });

const yearMarks = d3.selectAll(".year-mark")
  .datum(function() { return {year: parseInt(this.dataset.year)}; });

d3.select("#show-times")
  .on("click", () => {
    setCap(capAtYear === 0 ? initialCapYear : 0);
    focusArea("");
  });

setCap(initialCapYear);
focusArea("");
focusPosition("");
focusByUrl();

window.addEventListener('hashchange', focusByUrl);

let lastFocusNavigation = { key: "", at: 0 };

function navigateFocus(key, source = "click") {
  const now = Date.now();
  if (source === "click" && lastFocusNavigation.key === key && now - lastFocusNavigation.at < 350) {
    return;
  }
  if (source === "focus") {
    lastFocusNavigation = { key, at: now };
  }

  if (window.location.hash === '#' + key) {
    if (source !== "focus") {
      window.history.pushState({}, '', window.location.pathname + window.location.search);
    }
  } else {
    window.history.pushState({}, '', '#' + key);
  }
  focusByUrl();
}

function focusByUrl() {
  const hash = window.location.hash;
  if (hash.startsWith('#area-')) {
    focusPosition("");
    focusArea(hash.slice('#area-'.length));
  } else if (hash.startsWith('#position-')) {
    expandProduct(null, null);
    focusArea("");
    focusPosition(hash.slice('#position-'.length));
  } else if (hash.startsWith('#product-')) {
    d3.select(hash).each(expandProduct);
    focusPosition("");
    focusArea("");
  } else {
    focusPosition("");
    focusArea("");
  }
}

function layoutPositions() {
  const capStart = new Date(capAtYear === 0 ? bounds[0] : capAtYear, 0, 1);
  const handlePitch = positionsData.length > 0 ? positionHandleSpread / positionsData.length : 0;
  const svgHeight = parseFloat(svg.attr("height"));

  positions
    .classed("capped", d => (d.end || graphEndDate) < capStart)
    .style("top", "0px")
    .style("height", "0px")
    .each(function(d) {
      const visibleStart = d.start < capStart ? capStart : d.start;
      const startY = yD(visibleStart);
      const startX = 4 + d.index * handlePitch;
      const clampedY = Math.min(startY, svgHeight - 12);
      const cardEl = this.querySelector(".cv-position-card");
      const cardHeight = cardEl ? cardEl.offsetHeight : 220;
      const nearBottom = (clampedY + 8 + cardHeight) > (svgHeight - 4);
      const handleWidth = Math.max(150, positionHandleSpread - startX + 56);
      const cardLeft = Math.max(10, startX + handleWidth + 8);
      const cardTop = nearBottom
        ? Math.max(8, clampedY - cardHeight - 8)
        : clampedY + 8;

      d3.select(this)
        .style("left", "0px")
        .style("--cv-position-handle-left", `${startX}px`)
        .style("--cv-position-handle-top", `${Math.max(0, clampedY)}px`)
        .style("--cv-position-handle-width", `${handleWidth}px`)
        .style("--cv-position-card-left", `${cardLeft}px`)
        .style("--cv-position-card-top", `${cardTop}px`);
    });
}

function focusPosition(positionId) {
  positions
    .classed("expanded", d => d.id === positionId)
    .attr("aria-expanded", d => d.id === positionId ? "true" : "false");
}

// Horizontal product placement: spread products within their area's stream band,
// interpolating between the band widths of adjacent years.
function productLeft(d) {
  const pos = (d.num % 4 + 1.0) / 5.0;
  const yearStart = yD(new Date(d.year, 0, 1));
  const yearProgress = Math.abs((yD(d.date) - yearStart) / (yD(new Date(d.year, 11, 31)) - yearStart));
  const areaStack = currentStack[areaNums.get(d.area) || 0];
  const space0 = areaStack[d.year - bounds[0]];
  const space1 = yearProgress > .5
    ? areaStack[Math.min(years.length - 1, d.year - bounds[0] + 1)]
    : areaStack[Math.max(0, d.year - bounds[0] - 1)];
  const yMix = Math.abs(yearProgress - .5);
  return x(
    (1.0 - pos) * ((1 - yMix) * space0[0] + yMix * space1[0])
    + pos * ((1 - yMix) * space0[1] + yMix * space1[1]));
}

// Center of a product's kind icon (relative to the pin's left/top) in SVG coordinates.
function productAnchor(d) {
  return [productLeft(d) + 4, yD(d.date) - 9];
}

// Slightly bent arrow between two product icons, trimmed so it does not cover them.
function linkShape(l) {
  const [x0, y0] = productAnchor(l.source);
  const [x1, y1] = productAnchor(l.target);
  const dx = x1 - x0, dy = y1 - y0;
  const len = Math.hypot(dx, dy) || 1;
  const trim = Math.min(12, len / 3);
  const [ux, uy] = [dx / len, dy / len];
  const bend = .15 * len;
  return `M${x0 + ux * trim},${y0 + uy * trim}`
    + `Q${(x0 + x1) / 2 - uy * bend},${(y0 + y1) / 2 + ux * bend}`
    + ` ${x1 - ux * trim},${y1 - uy * trim}`;
}

function focusArea(areaName) {
  focus = areaName;
  areaInfos.classed("area-highlighted", a => a.id == areaName);

  currentStack = stacking(areaGraph);
  path.data(currentStack)
    .classed("area-focussed", a => {return a.key == areaName})
    .transition()
    .duration(400)
    .attr("d", graphShapes);
  yearMarks
    .classed("capped", d => d.year < capAtYear)
    .transition()
    .duration(400)
    .style("top", d => yD(new Date(d.year,0,1)) + "px")
    .style("left", d => x(currentStack[0][Math.max(0, d.year - bounds[0] - 1)][0] * .5 + currentStack[0][d.year - bounds[0]][0] *.5) + "px");
  products
    .classed("capped", d => d.year < capAtYear)
    .transition()
    .duration(400)
    .style("top", d => yD(d.date) + "px")
    .style("left", d => productLeft(d) + "px");
  links
    .classed("capped", l => l.source.year < capAtYear || l.target.year < capAtYear)
    .transition()
    .duration(400)
    .attr("d", linkShape);
  layoutPositions();
  if (areaName) expandProduct(null, null);
}

function expandProduct(event, product) {
  d3.select(expandedProduct).classed("expanded", false);
  d3.select(this).classed("expanded", true);
  expandedProduct = this;
  focussedProductId = this ? d3.select(this).datum().id : null;
  updateLinkHighlight();
  if (product) {
    focusPosition("");
    focusArea("");
  }
}

function setCap(cap) {
  capAtYear = cap;
  svg.attr("height", Math.min(height, yD(new Date(capAtYear, 0, 1)) + 30));
  layoutPositions();
}

</script>